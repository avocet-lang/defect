# Hotfix: `defer` 안에서 `return`하면 원래 반환값이 누수됨

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`PAT-4`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`return [7]`로 끝나는 함수의 `defer`가 다시 `return [9]`를 하면 먼저 계산한 `[7]`이 해제되지 않는다. `defer` 안의 `?`도 같다.

### 기대 동작

쓰이지 않게 된 반환값을 해제한다.

### 재현

케이스: [`testset/defects/defer_return_release.avo`](../../testset/defects/defer_return_release.avo)

```avocet
fn replace(log: mut [i64]) -> [i64] {
    defer {
        log.push(1)
        return [9]
    }
    return [7]
}

test "a return in defer releases the pending value" {
    let mut log: [i64] = []
    let result = replace(log)
    assert log == [1]
    assert result.len == 1
}
```

```text
avocet test --offline testset/defects/defer_return_release.avo
```

```text
error: Cranelift JIT failed: avocet-rt memory audit failed in test 'a return in defer releases the pending value': double_free=0, layout_mismatch=0, reclaimed_on_teardown=1
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 메모리 검사 실패 |
| `avocet run` (Debug) | 정상 종료 |
| `avocet run --release` | 정상 종료 |

네이티브 실행은 메모리 검사 결과를 보고하지 않고 정상 종료하지만 누수는 같다. 케이스의 본문을 100만 번 반복하면 최대 메모리가 Debug와 Release 모두 약 94MB가 된다. 아래 우회 코드를 같은 방식으로 반복하면 약 3MB다.

### 우회 방법

`defer` 안에서 반환하지 않는다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn replace(log: mut [i64]) -> [i64] {
    defer {
        log.push(1)
    }
    return [9]
}

test "workaround" {
    let mut log: [i64] = []
    let result = replace(log)
    assert log == [1]
    assert result.len == 1
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 반환 슬롯을 덮어쓸 때 이미 들어 있던 값을 해제하지 않는 것으로 보인다. `crates/avocet-mir/src/cfg_builder.rs`의 `defer` 처리를 먼저 조사한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 5: “Every object graph is acyclic, and reference counting reclaims it completely.” 명세는 `defer` 안의 `return`을 허용하는지, 어느 값을 반환하는지 정하지 않는다. 그래서 케이스는 반환값의 내용이 아니라 해제와 길이만 확인한다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/defer_return_release.avo`](../../testset/defects/defer_return_release.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] 반환 슬롯을 덮어쓰기 전에 이전 값을 해제한다. `defer` 안의 `return`을 금지하기로 하면 명세에 적고 거부하는 진단으로 바꾼다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a return in defer releases the pending value” 통과 | 미실행 |
| 네이티브 메모리 | 케이스의 본문을 100만 번 반복하는 프로그램의 최대 메모리 | Debug와 Release에서 반복 횟수에 따라 늘지 않음 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
