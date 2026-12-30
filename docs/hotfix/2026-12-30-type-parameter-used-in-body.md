# Hotfix: 본문에서만 쓰는 타입 매개변수에 타입 인자가 전달되지 않음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`IMP-3`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`T`가 매개변수와 반환 타입에 없고 본문에만 있으면, `count<str>(2)`처럼 타입 인자를 적어도 본문의 `T`가 바뀌지 않아 `E4017`이 된다. 제네릭 함수 안에서 `json.decode<T>`나 `Pool.new<T>()`를 쓰는 함수도 같다.

### 기대 동작

적은 타입 인자로 본문을 특수화한다.

### 재현

케이스: [`testset/defects/type_parameter_used_in_body.avo`](../../testset/defects/type_parameter_used_in_body.avo)

```avocet
fn count<T>(extra: i64) -> i64 {
    let items: [T] = []
    return items.len + extra
}

test "explicit type arguments reach the body" {
    assert count<str>(2) == 2
}
```

```text
avocet test --offline testset/defects/type_parameter_used_in_body.avo
```

```text
error: Cranelift JIT failed: native code generation does not support the binding 'items' of type '[T]' (T: missing concrete record or enum definition) in 'count__T' yet
```

`avocet check`는 위치를 함께 보고한다.

```text
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the binding 'items' of type '[T]' (T: missing concrete record or enum definition) in this body yet.
  --> testset/defects/type_parameter_used_in_body.avo:2:5
   | let items: [T] = []
   = not supported by native code generation
  --> testset/defects/type_parameter_used_in_body.avo:1:4
   = in this body
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the call 'count__T' in this body yet.
  --> testset/defects/type_parameter_used_in_body.avo:7:12
   | assert count<str>(2) == 2
   = not supported by native code generation
  --> testset/defects/type_parameter_used_in_body.avo:6:1
   = in this body
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | `E4017` |
| `avocet test` (JIT) | `E4017` |
| `avocet run` (Debug) | `E4017` |
| `avocet run --release` | `E4017` |

### 우회 방법

타입 매개변수를 매개변수의 타입에도 쓴다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn count<T>(items: [T], extra: i64) -> i64 {
    return items.len + extra
}

test "workaround" {
    let items: [str] = []
    assert count(items, 2) == 2
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 특수화 단계(`crates/avocet-mir/src/monomorph.rs`의 `infer_call_subst`)는 인자와 반환값의 타입만으로 타입 인자를 다시 추론하며, 호출에 적은 타입 인자는 쓰지 않는다. 시그니처에 없는 `T`는 추론할 근거가 없어 그대로 남는다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “Generic functions, methods with their own type parameters, and methods of generic impls are compiled once for each set of type arguments a program uses.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/type_parameter_used_in_body.avo`](../../testset/defects/type_parameter_used_in_body.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 타입 검사에서 정한 타입 인자를 호출에 담아 특수화 단계까지 전달하고, 추론은 이 값이 없을 때만 쓴다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “explicit type arguments reach the body” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
