# Hotfix: 타입이 열린 변수를 대입보다 먼저 읽으면 타입을 정하지 못함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`TYP-6`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`let mut best = none`을 반복문 안에서 `match best`로 읽은 뒤 대입하고 `i64?`로 반환하면 `E4017`이 된다. 진단에는 `current`의 타입이 `<error>`로 나온다. `[]`로 시작한 리스트를 타입이 정해지기 전에 읽는 `out[i - 1]`, `out.last()`도 같다.

### 기대 동작

`return best`에서 정한 `i64?`를 앞에서 읽은 자리에도 적용한다.

### 재현

케이스: [`testset/defects/open_binding_read_before_assignment.avo`](../../testset/defects/open_binding_read_before_assignment.avo)

```avocet
fn largest(values: [i64]) -> i64? {
    let mut best = none
    for value in values {
        best = match best {
            Some(current) => if value > current {
                value
            } else {
                current
            }
            none => value
        }
    }
    return best
}

test "the returned binding takes the return type" {
    assert largest([3, 9, 2]) == Some(9)
}
```

```text
avocet test --offline testset/defects/open_binding_read_before_assignment.avo
```

```text
error: Cranelift JIT failed: native code generation does not support the binding 'current' of type '<error>' (<error>: type is unresolved) in 'largest' yet
```

`avocet check`는 위치를 함께 보고한다.

```text
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the binding 'current' of type '<error>' (<error>: type is unresolved) in this body yet.
  --> testset/defects/open_binding_read_before_assignment.avo:5:13
   | Some(current) => if value > current {
   = not supported by native code generation
  --> testset/defects/open_binding_read_before_assignment.avo:1:4
   = in this body
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the call 'largest' in this body yet.
  --> testset/defects/open_binding_read_before_assignment.avo:17:12
   | assert largest([3, 9, 2]) == Some(9)
   = not supported by native code generation
  --> testset/defects/open_binding_read_before_assignment.avo:16:1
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

변수에 타입을 적는다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn largest(values: [i64]) -> i64? {
    let mut best: i64? = none
    for value in values {
        best = match best {
            Some(current) => if value > current {
                value
            } else {
                current
            }
            none => value
        }
    }
    return best
}

test "workaround" {
    assert largest([3, 9, 2]) == Some(9)
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 변수의 타입은 뒤에서 정하지만, 그 전에 읽은 식과 패턴의 타입은 `<error>`로 남겨 두고 다시 채우지 않는 것으로 보인다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “takes the rest from the uses that expect a type: an assignment, a `return`, a tail expression, an annotated `let`, an argument, a struct field, a tuple or list element, an enum payload, or an `if` or `match` branch it joins.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/open_binding_read_before_assignment.avo`](../../testset/defects/open_binding_read_before_assignment.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] 변수의 타입을 정한 뒤 그 변수를 읽은 식과 패턴의 타입을 다시 정한다. 끝까지 정하지 못하면 `E4017` 대신 표기가 필요하다는 타입 진단을 낸다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “the returned binding takes the return type” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
