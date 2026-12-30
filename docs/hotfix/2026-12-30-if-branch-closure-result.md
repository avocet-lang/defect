# Hotfix: `if` 분기 안의 클로저가 기대 타입을 받지 못함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`TYP-1`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`[[str]]` 자리에 둔 `if` 식의 분기에서 `[1, 2].map(|i| [])`를 쓰면 `E4017`이 된다. `if` 없이 같은 자리에 쓰면 통과한다.

### 기대 동작

분기의 기대 타입 `[[str]]`에서 클로저의 결과 타입 `[str]`을 정한다.

### 재현

케이스: [`testset/defects/if_branch_closure_result.avo`](../../testset/defects/if_branch_closure_result.avo)

```avocet
fn rows(empty: bool) -> [[str]] {
    let result: [[str]] = if empty {
        []
    } else {
        [1, 2].map(|i| [])
    }
    return result
}

test "an if branch passes its type to a closure" {
    assert rows(true) == []
    assert rows(false) == [[], []]
}
```

```text
avocet test --offline testset/defects/if_branch_closure_result.avo
```

```text
error: Cranelift JIT failed: native code generation does not support the call '$out3.push' in 'rows' yet
```

`avocet check`는 위치를 함께 보고한다.

```text
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the call '$out3.push' in this body yet.
  --> testset/defects/if_branch_closure_result.avo:5:9
   | [1, 2].map(|i| [])
   = not supported by native code generation
  --> testset/defects/if_branch_closure_result.avo:1:4
   = in this body
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the call 'rows' in this body yet.
  --> testset/defects/if_branch_closure_result.avo:11:12
   | assert rows(true) == []
   = not supported by native code generation
  --> testset/defects/if_branch_closure_result.avo:10:1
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

`if` 식 대신 분기마다 `return`한다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn rows(empty: bool) -> [[str]] {
    if empty {
        return []
    }
    return [1, 2].map(|i| [])
}

test "workaround" {
    assert rows(true) == []
    assert rows(false) == [[], []]
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 앞 분기의 `[]`와 타입을 합치는 과정에서 기대 타입이 뒤 분기의 클로저까지 전달되지 않는 것으로 보인다. `crates/avocet-hir/src/infer.rs`의 `unify_branch_types`와 `if` 식을 낮추는 코드를 먼저 조사한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “Type arguments the arguments do not determine come from the expected type: a `let` annotation, a `return`, a parameter, a struct field, a list element, an `if` or `match` branch, or a default.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/if_branch_closure_result.avo`](../../testset/defects/if_branch_closure_result.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] `if`와 `match`의 각 분기에 바깥의 기대 타입을 전달하고 컬렉션 메서드의 클로저 결과에도 적용한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “an if branch passes its type to a closure” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
