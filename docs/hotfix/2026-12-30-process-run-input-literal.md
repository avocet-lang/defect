# Hotfix: `process.run`의 입력에 `[u8]` 값을 넘기면 비정상 종료함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`TYP-2`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`process.run`의 세 번째 매개변수 `[u8]?`에 `[104, 105]`나 `[u8]` 변수를 넘기면 검사는 통과하지만 실행 중 비정상 종료한다. `Some([104, 105])`이나 `[u8]?` 변수는 정상이다.

### 기대 동작

인자를 `Some(value)`로 감싸 자식 프로세스의 표준 입력에 쓴다.

### 재현

케이스: [`testset/defects/process_run_input_literal.avo`](../../testset/defects/process_run_input_literal.avo)

```avocet
use std.process

test "run writes an input literal to the child" {
    let result = await process.run("cat", [], [104, 105], 5000, 100)
    let size = match result {
        Ok(output) => output.stdout.len
        Err(_) => -1
    }
    assert size == 2
}
```

```text
avocet test --offline testset/defects/process_run_input_literal.avo
```

아무것도 출력하지 않고 signal 11로 종료한다.

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 비정상 종료(signal 11) |
| `avocet run` (Debug) | 비정상 종료(signal 11) |
| `avocet run --release` | 비정상 종료(signal 11) |

### 우회 방법

인자를 직접 `Some`으로 감싼다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
use std.process

test "workaround" {
    let result = await process.run("cat", [], Some([104, 105]), 5000, 100)
    let size = match result {
        Ok(output) => output.stdout.len
        Err(_) => -1
    }
    assert size == 2
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 표준 라이브러리 호출의 인자 검사(`crates/avocet-hir/src/lower/std_sys.rs`)가 대입할 수 있는지만 확인하고 사용자 함수의 호출에 쓰는 `coerce_optional`을 부르지 않는다. 그래서 실행 코드는 감싸지 않은 리스트를 옵션으로 읽는다.
- 근거: 위 재현 결과와 시험 수정. 컴파일러 사본의 그 자리에 `coerce_optional` 호출을 넣자 케이스가 통과했다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Optional: “A `T` where a `T?` is expected (binding, argument, field, return, branch) becomes `Some(value)`”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/process_run_input_literal.avo`](../../testset/defects/process_run_input_literal.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 표준 라이브러리 함수의 인자에도 `coerce_optional`을 적용한다. `T?` 매개변수가 있는 다른 표준 함수도 함께 확인한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “run writes an input literal to the child” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
