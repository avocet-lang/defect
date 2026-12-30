# Hotfix: 제네릭 인스턴스와 이름이 같은 함수가 충돌함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`MOD-2`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`size<T>`를 `i64`로 호출하는 프로그램에 `size__i64` 함수가 있으면 두 함수를 모두 `E4017`로 거부한다. 구조체 `opt_Foo`와 `Foo?`의 인스턴스처럼 타입 이름도 충돌한다.

### 기대 동작

두 함수를 서로 다른 함수로 컴파일한다.

### 재현

케이스: [`testset/defects/generic_instance_name_collision.avo`](../../testset/defects/generic_instance_name_collision.avo)

```avocet
fn size<T>(value: T) -> i64 {
    return 1
}

fn size__i64(value: i64) -> i64 {
    return 100
}

test "a function named like a generic instance is separate" {
    assert size(1) == 1
    assert size__i64(1) == 100
}
```

```text
avocet test --offline testset/defects/generic_instance_name_collision.avo
```

```text
error: Cranelift JIT failed: native code generation does not support 'size__i64' yet
```

`avocet check`는 위치를 함께 보고한다.

```text
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support this body yet.
  --> testset/defects/generic_instance_name_collision.avo:1:4
   | fn size<T>(value: T) -> i64 {
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support this body yet.
  --> testset/defects/generic_instance_name_collision.avo:5:4
   | fn size__i64(value: i64) -> i64 {
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the call 'size__i64' in this body yet.
  --> testset/defects/generic_instance_name_collision.avo:10:12
   | assert size(1) == 1
   = not supported by native code generation
  --> testset/defects/generic_instance_name_collision.avo:9:1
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

충돌하는 함수의 이름을 바꾼다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn size<T>(value: T) -> i64 {
    return 1
}

fn size_i64(value: i64) -> i64 {
    return 100
}

test "workaround" {
    assert size(1) == 1
    assert size_i64(1) == 100
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 인스턴스의 이름을 `함수__타입` 형태로 만들고 사용자 이름과 구분하는 표시를 넣지 않는다(`crates/avocet-mir/src/monomorph.rs`의 `instantiate_fn`, `mangle_ty`). 사용자가 쓸 수 있는 이름과 같아진다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “Generic functions, methods with their own type parameters, and methods of generic impls are compiled once for each set of type arguments a program uses.” 명세는 `__`가 든 이름을 금지하지 않는다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/generic_instance_name_collision.avo`](../../testset/defects/generic_instance_name_collision.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 인스턴스 이름에 소스에서 쓸 수 없는 문자를 넣고, 타입 이름은 길이를 붙이는 등 서로 겹치지 않게 만든다. 이름에 기대는 다른 단계도 함께 고친다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a function named like a generic instance is separate” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
