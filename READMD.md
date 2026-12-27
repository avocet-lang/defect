# defect

`defect`는 Avocet 컴파일러가 언어 규약에 맞게 동작하는지 점검하는 회귀 테스트 도구다. `testset/`의 단일 `.avo` 파일과 Avocet 프로젝트를 차례로 컴파일하고 테스트하며, 실제 결과를 대응하는 JSON 파일의 기대 결과와 비교한다.

## 사용법

Avocet 컴파일러를 `PATH`에 둔 상태에서 이 저장소의 루트에서 실행한다.

```text
avocet run --offline
```

다른 테스트 폴더를 사용할 때는 `avocet run --offline -- 경로`로 지정한다. 검증할 컴파일러를 선택하려면 환경 변수 `AVOCET`에 해당 실행 파일의 경로를 설정한다.

각 케이스의 `PASS` 또는 `FAIL`과 전체 집계를 출력한다. 종료 코드는 모든 케이스가 통과하면 `0`, 실패한 케이스가 있으면 `1`, 인수나 테스트 디렉터리 등 실행 준비에 오류가 있으면 `2`다.

컴파일 단계는 `avocet build --offline --emit-obj`로 네이티브 오브젝트를 생성한다. 따라서 `main`이 없는 단일 파일이나 라이브러리도 검사할 수 있다. 오브젝트와 진단 캡처에는 임시 디렉터리를 사용한다. 프로젝트의 잠금 파일과 캐시는 Avocet의 기본 경로에 생성될 수 있다.

## 테스트 케이스

`testset/`에는 컴파일과 테스트가 모두 성공하는 케이스, 컴파일러가 규약 위반을 거부하는 케이스, 컴파일은 성공하고 테스트 실행 중 오류가 발생하는 케이스를 둔다. 기대 결과는 [Avocet 명세](docs/spec.md)를 기준으로 작성한다.

샘플은 검사하는 언어 기능에 따라 `testset/`의 하위 폴더에 둔다.

| 폴더 | 검사 대상 |
| --- | --- |
| [`lexical/`](testset/lexical/) | 문자열 이스케이프 |
| [`numeric/`](testset/numeric/) | 숫자 타입 변환과 정수 나눗셈 |
| [`control_flow/`](testset/control_flow/) | `match` 분기의 완전성 |
| [`collections/`](testset/collections/) | 리스트 변경과 복사본의 독립성 |
| [`modules/`](testset/modules/) | 프로젝트 내부 모듈 가져오기와 공개 범위 |
| [`contracts/`](testset/contracts/) | 레코드 불변식 |

단일 `.avo` 파일은 같은 폴더에 기본 이름이 같은 `.json` 파일을 둔다. 프로젝트는 `Avocet.toml` 옆에 `expected.json`을 둔다. 프로젝트 내부의 `.avo` 파일들은 프로젝트 케이스에 함께 포함된다.

| JSON 키 | 기록할 내용 |
| --- | --- |
| `compile` | 케이스의 컴파일 결과 |
| `tests` | 실행할 `test` 블록별 기대 결과의 배열 |

`compile`과 `tests`의 각 항목은 `status`에 `success` 또는 `failure`를 기록한다. `failure`에는 예상 오류 코드 `error_code`를 함께 기록한다. 컴파일 실패를 기대하면 주 오류 위치가 가리킬 파일을 `compile.file`에 기록한다.

컴파일과 테스트 항목의 `file`은 기대 결과 JSON이 있는 폴더를 기준으로 한 상대 경로다. 경로 구분자는 `/`를 사용한다. 테스트 항목의 `name`은 `test "…"`에 선언한 한 줄짜리 이름과 정확히 일치해야 한다. `file`과 `name`의 조합으로 블록을 식별하며, 같은 파일 안에서는 테스트 이름을 고유하게 지정한다.

컴파일 실패를 기대하거나, 컴파일은 성공하지만 실행할 블록이 없는 케이스는 `tests: []`로 기록한다.

다음 프로젝트는 `src/main.avo`에서 모듈의 비공개 함수에 접근하므로 `E4011`을 기대한다.

```json
{
  "compile": {
    "status": "failure",
    "file": "src/main.avo",
    "error_code": "E4011"
  },
  "tests": []
}
```

다음 케이스의 두 블록은 같은 파일에 있다. 첫 블록은 0 나눗셈 오류를, 두 번째 블록은 정상 결과를 기대한다.

```json
{
  "compile": { "status": "success" },
  "tests": [
    {
      "file": "integer_division_by_zero.avo",
      "name": "division with a zero divisor traps at runtime",
      "status": "failure",
      "error_code": "E3020"
    },
    {
      "file": "integer_division_by_zero.avo",
      "name": "division with a positive divisor returns the quotient",
      "status": "success"
    }
  ]
}
```

## 실행과 판정

1. `testset/`의 하위 폴더를 순회하며 케이스와 대응하는 JSON 파일을 읽는다.
2. 케이스를 컴파일하고 `compile`의 기대 결과와 비교한다. 예상한 컴파일 실패는 같은 오류 진단에서 오류 코드와 주 오류 위치의 파일 경로가 모두 일치해야 한다. 컴파일에 실패하면 테스트 실행을 건너뛴다.
3. 컴파일에 성공하면 각 테스트 블록을 실행한다. 실행 순서와 관계없이 파일과 이름으로 대응하는 기대 결과를 찾아 비교한다. 한 블록이 실패해도 나머지 블록을 확인한다.
4. 실패를 기대한 테스트 블록은 필터를 적용해 다시 실행하고 실제 오류 코드를 확인한다. 모든 결과가 일치하면 케이스를 통과로 판정한다. 기대한 블록의 결과가 누락되거나 JSON에 없는 블록이 실행되면 케이스를 실패로 판정한다.
