# Hotfix: `task.scope` 클로저의 `?`가 맞지 않는 반환 타입을 통과시킴

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`ASY-2`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`task.scope`에 넘긴 `async` 블록이 튜플을 반환하면서 `?`로 오류를 전파해도 통과한다. 오류를 담을 `Result`가 없는 타입이며, 만든 프로그램은 비정상 종료한다. 스코프 밖의 `async` 블록과 클로저에서는 `E4001`로 거부한다.

### 기대 동작

스코프의 `async` 블록도 `E4001`로 거부한다.

### 재현

케이스: [`testset/defects/scope_question_mark_return.avo`](../../testset/defects/scope_question_mark_return.avo)

```avocet
fn load() -> Result<i64, str> {
    return Ok(1)
}

pub async fn main() {
    let pair = await task.scope(|s| async {
        let handle = s.spawn(|| load())
        return ((await handle)?, 1)
    })
}
```

```text
avocet test --offline testset/defects/scope_question_mark_return.avo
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
| `avocet run` (Debug) | 비정상 종료(signal 11) |
| `avocet run --release` | 비정상 종료(signal 11) |

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 스코프 클로저의 반환 타입을 정할 때 `?`가 요구하는 `Result`와 `return`의 타입을 서로 대조하지 않는 것으로 보인다. `crates/avocet-hir/src/lower.rs`에서 일반 `async` 블록과 스코프 클로저의 처리를 비교한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 6: “`return` and `?` in it leave the closure, not the enclosing function, and its result type comes from its returns and last value; the same holds for an `async` block.” `?`의 오류와 튜플을 함께 담는 결과 타입은 없다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/scope_question_mark_return.avo`](../../testset/defects/scope_question_mark_return.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] 스코프 클로저에도 일반 `async` 블록과 같은 반환 타입 검사를 적용한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | `E4001`로 컴파일을 거부 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
