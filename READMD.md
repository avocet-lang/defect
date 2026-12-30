# defect

`defect`는 Avocet 컴파일러가 언어 규약에 맞게 동작하는지 점검하는 회귀 테스트 도구다. `testset/`의 단일 `.avo` 파일과 Avocet 프로젝트를 차례로 컴파일하고 테스트하며, 실제 결과를 대응하는 JSON 파일의 기대 결과와 비교한다.

## 사용법

Avocet 컴파일러를 `PATH`에 둔 상태에서 이 저장소의 루트에서 실행한다.

```text
avocet run --offline
```

다른 테스트 폴더를 사용할 때는 `avocet run --offline -- 경로`로 지정한다. 검증할 컴파일러를 선택하려면 환경 변수 `AVOCET`에 해당 실행 파일의 경로를 설정한다.

기본 텍스트 출력은 케이스를 시작할 때 진행 상황을 표시하고, 테스트 명령이 끝날 때마다 해당 출력을 보여 준다. 전체 평가가 끝나면 케이스를 폴더별로 묶어 `PASS` 또는 `FAIL`을 출력한다. 통과한 케이스에는 일치한 블록 수 또는 예상대로 발생한 컴파일 오류 코드(`reject E####`)를 표시한다. 실패한 케이스의 소스 경로(`source:`)와 진단은 해당 행 아래에 표시한다. 소스 경로는 현재 디렉터리를 기준으로 한 상대 경로다.

| 옵션 | 동작 |
| --- | --- |
| `--verbose` | 진행 로그에 모든 테스트 블록의 실제 결과를 추가하고, 실패한 블록의 오류 메시지와 소스 파일의 경로도 표시한다. 블록 실행 전에 실패한 케이스는 케이스 파일 또는 프로젝트 폴더의 경로를 표시한다. |
| `--quiet` | 실패한 케이스와 소스 경로, 진단, 최종 집계만 출력한다. |
| `--format json` | 진행 로그 없이 표준 출력에 JSON 문서 하나를 출력한다. 문서에는 `schema_version`, `status`, `summary`, `cases`가 있으며, 각 케이스에 컴파일 결과와 블록별 기대값·실제값·오류 코드가 들어간다. |
| `--color on` / `--color off` | 텍스트의 ANSI 색상과 폴더 경로의 굵은 글씨를 켜거나 끈다. 기본값은 `on`이다. JSON에는 색상 코드가 들어가지 않는다. |

`--verbose`와 `--quiet`는 함께 사용할 수 없다. JSON 형식을 선택하면 텍스트 출력 옵션과 관계없이 같은 JSON 형식을 사용한다.

```text
avocet run --offline -- --verbose --color off
avocet run --offline -- --quiet
avocet run --offline -- --format json
```

마지막 두 줄에는 케이스 통과·실패 수와 실제 컴파일 결과 및 일치한 블록 수가 나온다.

```text
PASS 32 passed, 0 failed
22 compile-pass · 10 compile-fail · 42 matched blocks
```

`compile-fail`에는 예상대로 거부된 케이스도 포함한다. 컴파일 결과를 확인할 수 없는 케이스는 컴파일 집계에서 제외한다. `matched blocks`에는 예상한 오류 코드로 실패한 블록과 일부 블록만 일치한 케이스의 일치분도 포함한다. 종료 코드는 전체 통과 시 `0`, 케이스 실패 시 `1`, 실행 준비 오류 시 `2`다.

컴파일 단계는 `avocet build --offline --emit-obj`로 네이티브 오브젝트를 생성한다. 따라서 `main`이 없는 단일 파일이나 라이브러리도 검사할 수 있다. 오브젝트와 진단 캡처에는 임시 디렉터리를 사용한다. 프로젝트의 잠금 파일과 캐시는 Avocet의 기본 경로에 생성될 수 있다.

## 테스트 케이스

`testset/`에는 컴파일과 테스트가 모두 성공하는 케이스, 컴파일러가 규약 위반을 거부하는 케이스, 컴파일은 성공하고 테스트 실행 중 오류가 발생하는 케이스를 둔다. 기대 결과는 [Avocet 명세](docs/spec.md)를 기준으로 작성한다.

샘플은 검사하는 언어 기능에 따라 `testset/`의 하위 폴더에 둔다.

| 폴더 | 검사 대상 |
| --- | --- |
| [`lexical/`](testset/lexical/) | 문자열 이스케이프 |
| [`numeric/`](testset/numeric/) | 숫자 타입 변환, 정수 나눗셈, 시프트 대입, 오버플로 |
| [`control_flow/`](testset/control_flow/) | `match` 분기의 완전성 |
| [`collections/`](testset/collections/) | 리스트 인덱스, 가변 인자, 맵 갱신과 복사본의 독립성 |
| [`modules/`](testset/modules/) | 프로젝트 내부 모듈 가져오기, 공개 범위, 제네릭 특수화 |
| [`contracts/`](testset/contracts/) | 선행 조건과 레코드 불변식 |
| [`types/`](testset/types/) | 중첩 제네릭과 옵션 깊이별 동등 비교 |
| [`defects/`](testset/defects/) | 결함 진단에서 찾은 컴파일러 결함의 재현 코드. 기대 결과는 명세를 따르므로 고치지 않은 결함은 `FAIL`이 된다. 수정 계획을 완료한 결함의 `FAIL`은 회귀를 뜻한다. 결함별 설명은 [`docs/hotfix/`](docs/hotfix/README.md)(진행 중)와 [`docs/hotfix/completed/`](docs/hotfix/completed/README.md)(완료), 진단 범위는 [`docs/checklist.md`](docs/checklist.md)에 있다 |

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

## 핫픽스 회귀 케이스

출처 경로는 Avocet 컴파일러 저장소의 `docs/hotfix/` 기준이다. 계약식 케이스는 회귀 검증을 기다리는 계획에서 JIT로 실행할 수 있는 동작을 검사한다.

| 케이스 | 핫픽스 문서 |
| --- | --- |
| [중첩 제네릭 닫기와 우시프트](testset/types/nested_generic_closing.avo) | `completed/2026-12-23-nested-generic-closing.md` |
| [같은 옵션 깊이 비교](testset/types/optional_depth_equality.avo), [다른 옵션 깊이 거부](testset/types/optional_depth_mismatch.avo) | `completed/2026-12-26-optional-depth-equality.md` |
| [시프트 복합 대입 횟수](testset/numeric/compound_shift_count.avo) | `completed/2026-12-26-compound-shift-count-type.md` |
| [좁은 정수 튜플 필드의 복합 대입](testset/numeric/narrow_tuple_assignment.avo) | `completed/2026-12-26-typed-numeric-conversion.md` |
| [상수 리스트 인덱스](testset/collections/const_list_index.avo) | `completed/2026-12-26-const-list-index.md` |
| [서로 다른 필드의 가변 인자](testset/collections/disjoint_mutable_places.avo), [겹칠 수 있는 가변 인자 거부](testset/collections/overlapping_mutable_places.avo) | `completed/2026-12-26-mutable-place-arguments.md` |
| [맵 갱신 중 우변의 변경 보존](testset/collections/map_entry_writeback.avo) | `completed/2026-12-26-map-entry-writeback.md` |
| [가져온 레코드의 불변식](testset/contracts/imported_record_invariant/) | `completed/2026-12-25-imported-struct-invariant.md` |
| [다른 모듈에서 제네릭 특수화](testset/modules/cross_module_generic_self_type/) | `completed/2026-12-26-cross-module-self-qualified-types.md` |
| [공개 시그니처의 비공개 타입 거부](testset/modules/private_type_in_public_signature/) | `completed/2026-12-26-public-function-private-types.md` |
| [계약식의 단축 평가와 부호 없는 비교](testset/contracts/contract_conditions.avo) | `2026-12-27-contract-condition-semantics.md` |

## RFC 회귀 케이스

RFC 번호는 Avocet 컴파일러 저장소의 `docs/rfcs/` 기준이다. 아래 케이스는 Avocet 0.1.7의 네이티브 빌드와 JIT 테스트에서 확인했다.

| 케이스 | RFC | 검사 대상 |
| --- | --- | --- |
| [리스트 읽기·쓰기 경계](testset/collections/list_read_write_bounds.avo) | 0009, 0014 | 유효한 첫·마지막 인덱스, 음수 읽기와 길이 위치의 쓰기에서 `E3023` |
| [반복 스냅샷](testset/collections/iteration_snapshot.avo) | 0018 | 순회 중 맵 변경이 방문 대상을 바꾸지 않는지, 감소 범위가 끝값을 제외하는지 |
| [옵션을 담은 맵의 동등 비교](testset/collections/map_optional_equality.avo) | 0019 | 삽입 순서와 무관한 비교, 누락된 키와 저장된 `none` 구분 |
| [모듈 간 어트리뷰트 사용](testset/modules/attribute_api_status/) | 0020 | `@inline`과 `@deprecated` 함수의 컴파일 및 호출 |
| [부동소수점 비교와 경계](testset/numeric/floating_point_bounds.avo) | 0022 | 부호 있는 0, NaN, 잘못된 `clamp` 경계의 `E3025` |
| [Pool ID 수명](testset/collections/pool_id_lifetime.avo) | 0023 | 풀 간 ID 구분, 슬롯 재사용 뒤 이전 ID의 유효성, 복사본 보존 |
| [로컬 패키지 의존성](testset/modules/local_package_dependency/) | 0024 | 오프라인에서 경로 의존성과 내보낸 하위 모듈 해석 |

다음 초안의 구문과 API는 현재 컴파일러가 거부한다. 각 JSON에는 현재 오류 코드와 주 진단 파일을 기대값으로 기록했다. 기능이 지원되기 시작하면 이 기대값을 검토해야 한다.

| 미지원 케이스 | RFC | 현재 빌드 진단 |
| --- | --- | --- |
| [리스트의 `fold_while` 호출](testset/collections/fold_while_unavailable.avo) | 0017 | `E4008` |
| [`Pool64` 생성](testset/collections/pool64_unavailable.avo) | 0027 | `E4002` |
| [프로젝트 하위 모듈의 `extern struct` 선언](testset/modules/extern_struct_unavailable/) | 0026 | `E1020` |
