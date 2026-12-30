# Hotfix: `fold`를 `none`으로 시작하면 중간 상태가 누수됨

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`OWN-7`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`fold(none, |last: [i64]?, item| Some(item))`는 결과가 맞지만 중간 상태를 해제하지 않는다. `Some([9])`로 시작하면 누수가 없다.

### 기대 동작

덮어쓴 중간 상태를 모두 해제한다.

### 재현

케이스: [`testset/defects/fold_none_initial_release.avo`](../../testset/defects/fold_none_initial_release.avo)

```avocet
test "fold releases states that start from none" {
    let result = [[1], [2]].fold(none, |last: [i64]?, item| Some(item))
    assert result == Some([2])
}
```

```text
avocet test --offline testset/defects/fold_none_initial_release.avo
```

```text
error: Cranelift JIT failed: avocet-rt memory audit failed in test 'fold releases states that start from none': double_free=0, layout_mismatch=0, reclaimed_on_teardown=2
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 메모리 검사 실패 |
| `avocet run` (Debug) | 정상 종료 |
| `avocet run --release` | 정상 종료 |

네이티브 실행은 메모리 검사 결과를 보고하지 않고 정상 종료하지만 누수는 같다. 케이스의 본문을 100만 번 반복하면 최대 메모리가 Debug와 Release 모두 약 186MB가 된다. 아래 우회 코드를 같은 방식으로 반복하면 약 3MB다.

### 우회 방법

타입을 적은 변수와 `for`를 쓴다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
test "workaround" {
    let mut result: [i64]? = none
    for item in [[1], [2]] {
        result = Some(item)
    }
    assert result == Some([2])
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): `fold`를 낮추는 코드(`crates/avocet-hir/src/lower/core_methods.rs`)가 누적 변수의 타입을 초깃값만으로 정한다. `none`의 원소 타입은 아직 열려 있으므로 누적 변수의 타입도 정해지지 않은 채 남고, 해제 코드가 만들어지지 않는다.
- 근거: 위 재현 결과와 시험 수정. 컴파일러 사본에서 초깃값의 타입이 열려 있을 때 클로저의 결과 타입을 쓰게 하자 케이스가 통과했다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 5: “Every object graph is acyclic, and reference counting reclaims it completely.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/fold_none_initial_release.avo`](../../testset/defects/fold_none_initial_release.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 초깃값의 타입이 열려 있으면 클로저의 매개변수 표기와 결과 타입으로 누적 변수의 타입을 정한다. `[]`, `{:}`, `Ok(x)`로 시작하는 경우도 확인한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “fold releases states that start from none” 통과 | 미실행 |
| 네이티브 메모리 | 케이스의 본문을 100만 번 반복하는 프로그램의 최대 메모리 | Debug와 Release에서 반복 횟수에 따라 늘지 않음 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
