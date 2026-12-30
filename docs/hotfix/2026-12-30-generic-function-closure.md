# Hotfix: 제네릭 함수 안에서 클로저를 쓸 수 없음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`GEN-5`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

타입 매개변수가 있는 함수에서 클로저를 변수에 담거나 반환하면 `E4017`이 된다. 불변 값만 캡처해도 같다. 함수 값, `async` 블록, `task.scope`, `task.timeout`도 제네릭 함수 안에서는 거부한다.

### 기대 동작

일반 함수와 같이 클로저를 만들고 반환한다.

### 재현

케이스: [`testset/defects/generic_function_closure.avo`](../../testset/defects/generic_function_closure.avo)

```avocet
fn call_with<T>(value: T, step: i64) -> i64 {
    let add = |x: i64| x + step
    return add(2)
}

fn constant<T>(value: T) -> fn() -> T {
    return || value
}

test "a generic function calls a closure" {
    assert call_with("a", 1) == 3
}

test "a generic function returns a closure" {
    assert constant("a")() == "a"
}
```

```text
avocet test --offline testset/defects/generic_function_closure.avo
```

```text
error[E4017]: Native code generation does not support closures with mutable or scoped captures yet.
  --> testset/defects/generic_function_closure.avo:2:15
   | let add = |x: i64| x + step
   = capture immutable values
error[E4017]: Native code generation does not support closures with mutable or scoped captures yet.
  --> testset/defects/generic_function_closure.avo:7:12
   | return || value
   = capture immutable values
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | `E4017` |
| `avocet test` (JIT) | `E4017` |
| `avocet run` (Debug) | `E4017` |
| `avocet run --release` | `E4017` |

### 우회 방법

클로저를 만드는 부분을 타입 매개변수가 없는 함수로 옮긴다. 캡처하는 값의 타입이 타입 매개변수이면 쓸 수 없다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn adder(step: i64) -> fn(i64) -> i64 {
    return |x: i64| x + step
}

fn call_with<T>(value: T, step: i64) -> i64 {
    let add = adder(step)
    return add(2)
}

test "workaround" {
    assert call_with("a", 1) == 3
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 클로저를 별도 함수로 빼내는 단계(`crates/avocet-mir/src/task_outline.rs`)는 타입 매개변수가 없는 함수만 처리한다. 반면 지원 여부를 검사하는 단계(`crates/avocet-mir/src/codegen_support.rs`)는 제네릭 원본도 방문하므로, 빼내지 않은 클로저를 미지원으로 보고한다. 특수화한 인스턴스 자체는 앞 단계에서 처리된다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 6: “A first-class closure can be stored, passed or returned.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/generic_function_closure.avo`](../../testset/defects/generic_function_closure.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 지원 검사가 제네릭 원본을 건너뛰거나 특수화한 인스턴스만 보게 한다. 인스턴스를 만들지 않은 제네릭 함수에서도 필요한 진단은 남긴다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a generic function calls a closure” 통과, “a generic function returns a closure” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
