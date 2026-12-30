# Hotfix: 제네릭 함수로 `TaskHandle`을 반환해도 통과함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S3` | 진단 항목: [`IMP-9`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`fn same<T>(value: T) -> T`에 `TaskHandle`을 넘겨 돌려받는 코드가 통과한다. 핸들을 제네릭 `mut` 매개변수에 대입하는 코드도 통과한다. 제네릭이 아닌 함수에서는 `E2044`로 거부한다.

### 기대 동작

타입 인자가 `TaskHandle`인 인스턴스도 `E2044`로 거부한다.

### 재현

케이스: [`testset/defects/task_handle_generic_function.avo`](../../testset/defects/task_handle_generic_function.avo)

```avocet
fn answer() -> i64 {
    return 42
}

fn same<T>(value: T) -> T {
    return value
}

pub async fn main() {
    let result = await task.scope(|s| async {
        let handle = same(s.spawn(|| answer()))
        return await handle
    })
    println(result)
}
```

```text
avocet test --offline testset/defects/task_handle_generic_function.avo
```

```text
test result: ok. 0 passed; 0 failed
```

거부해야 할 프로그램이 통과한다.

`run`은 케이스를 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 통과 |
| `avocet run` (Debug) | 정상 종료 |
| `avocet run --release` | 정상 종료 |

## 영향과 원인

- 영향받는 타깃: 타입 검사를 거치는 모든 타깃. WASM은 확인하지 않았다.
- 원인 판단(확인): 함수 밖으로 나가는 핸들을 찾는 검사(`crates/avocet-mir/src/async_lower.rs`의 `check_fn_orphan_task_escapes`)가 특수화보다 먼저 실행되므로(`crates/avocet-mir/src/lib.rs`), 반환 타입을 `T`로만 본다. 특수화한 뒤에는 다른 값에 담긴 핸들만 다시 검사한다(`scoped_storage::check_instances`).
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §6.1: “A `TaskHandle<T>` or `TaskScope` cannot be returned from a function or closure, nor assigned to a `mut` parameter or a variable outside the scope (`E2044`).”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/task_handle_generic_function.avo`](../../testset/defects/task_handle_generic_function.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 특수화한 함수에도 반환과 `mut` 매개변수 대입 검사를 실행한다. 같은 원본에서 나온 중복 보고는 한 번만 낸다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | `E2044`로 컴파일을 거부 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
