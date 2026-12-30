# Hotfix: 타입 매개변수와 인자의 타입 이름이 같으면 추론에 실패함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`MOD-2`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`fn apply<T, U>`에 사용자 구조체 `U`의 값을 넘기면 타입 매개변수 `U`를 추론할 수 없다며 `E4001`로 거부한다. 타입 매개변수의 이름을 바꾸면 통과한다.

### 기대 동작

함수의 `U`와 구조체 `U`를 구분해 `T = U`(구조체), `U = str`로 추론한다.

### 재현

케이스: [`testset/defects/type_parameter_name_collision.avo`](../../testset/defects/type_parameter_name_collision.avo)

```avocet
struct U {
    name: str
}

fn apply<T, U>(value: T, f: fn(T) -> U) -> U {
    return f(value)
}

test "a type parameter shares its name with a type argument" {
    assert apply(U { name: "x" }, |u| u.name) == "x"
}
```

```text
avocet test --offline testset/defects/type_parameter_name_collision.avo
```

```text
test "a type parameter shares its name with a type argument" ... FAILED
error[E4001]: Cannot infer type parameter 'U' of 'apply' from the arguments or the expected type.
  --> testset/defects/type_parameter_name_collision.avo:10:12
   | assert apply(U { name: "x" }, |u| u.name) == "x"
   = write the type arguments: 'apply<U, U>'
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | `E4001` |
| `avocet test` (JIT) | `E4001` |
| `avocet run` (Debug) | `E4001` |
| `avocet run --release` | `E4001` |

### 우회 방법

함수의 타입 매개변수 이름을 바꾼다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
struct U {
    name: str
}

fn apply<T, R>(value: T, f: fn(T) -> R) -> R {
    return f(value)
}

test "workaround" {
    assert apply(U { name: "x" }, |u| u.name) == "x"
}
```

## 영향과 원인

- 영향받는 타깃: 타입 검사를 거치는 모든 타깃. WASM은 확인하지 않았다.
- 원인 판단(확인): 타입 매개변수와 이름 있는 타입을 같은 형태(`Ty::Named`)로 나타낸다. 인자를 검사할 때 `fn(T) -> U`에 먼저 추론한 `T = U`를 넣은 뒤 아직 모르는 매개변수 `U`를 지우면서(`crates/avocet-hir/src/ty.rs`의 `erase_params`) 구조체 `U`까지 지운다. 클로저의 매개변수 타입을 잃어 결과 타입도 정하지 못한다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “This includes calls from other modules and packages with the caller's own types” 호출하는 쪽의 타입 이름이 함수의 타입 매개변수와 겹치지 않아야 한다는 규칙은 없다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/type_parameter_name_collision.avo`](../../testset/defects/type_parameter_name_collision.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 치환 전에 모르는 매개변수를 먼저 지우거나, 호출마다 타입 매개변수에 겹치지 않는 이름을 붙인다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a type parameter shares its name with a type argument” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
