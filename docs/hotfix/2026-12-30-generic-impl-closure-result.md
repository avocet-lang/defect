# Hotfix: 제네릭 `impl`의 메서드에서 `T`를 반환하는 클로저를 만들 수 없음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`GEN-5`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`impl<T> Box<T>`의 메서드가 `T`를 반환하는 클로저를 만들면 `E4017`이 된다. 진단은 `T`를 정의가 없는 타입으로 본다.

### 기대 동작

`Box<i64>`의 인스턴스에서 `i64`를 반환하는 클로저를 만든다.

### 재현

케이스: [`testset/defects/generic_impl_closure_result.avo`](../../testset/defects/generic_impl_closure_result.avo)

```avocet
struct Box<T> {
    value: T
}

impl<T> Box<T> {
    fn getter(self) -> fn() -> T {
        let value = self.value
        return || value
    }
}

test "a closure of a generic impl returns its type parameter" {
    let get = Box { value: 7 }.getter()
    assert get() == 7
}
```

```text
avocet test --offline testset/defects/generic_impl_closure_result.avo
```

```text
error: Cranelift JIT failed: native code generation does not support a return value of type 'T' (T: missing concrete record or enum definition) in '$closure$0' yet
```

`avocet check`는 위치를 함께 보고한다.

```text
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support a return value of type 'T' (T: missing concrete record or enum definition) in this body yet.
  --> testset/defects/generic_impl_closure_result.avo:8:19
   | return || value
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | `E4017` |
| `avocet test` (JIT) | `E4017` |
| `avocet run` (Debug) | `E4017` |
| `avocet run --release` | `E4017` |

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 클로저를 빼내는 단계(`crates/avocet-mir/src/task_outline.rs`)는 함수 자신의 타입 매개변수만 확인한다. `impl`에 선언한 매개변수는 확인하지 않아, 제네릭 `impl`의 원본 메서드에서도 클로저를 빼내고 `T`가 그대로 남은 함수를 만든다. [제네릭 함수의 클로저 결함](2026-12-30-generic-function-closure.md)은 원본을 건너뛰어서 생기고, 이 결함은 원본을 건너뛰지 않아서 생긴다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “Generic functions, methods with their own type parameters, and methods of generic impls are compiled once for each set of type arguments a program uses.” §3 규칙 6: “A first-class closure can be stored, passed or returned.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/generic_impl_closure_result.avo`](../../testset/defects/generic_impl_closure_result.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] `impl`에 타입 매개변수가 있는 원본 메서드는 클로저를 빼내는 대상에서 제외하고, 특수화한 메서드에서만 빼낸다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a closure of a generic impl returns its type parameter” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
