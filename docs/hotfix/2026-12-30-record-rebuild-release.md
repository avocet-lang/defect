# Hotfix: 반복문에서 레코드를 자신의 필드로 다시 만들면 메모리가 누수됨

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`OWN-7`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`push`로 바꾼 레코드를 반복문에서 `state = State { items: state.items, tags: tags }`로 다시 만들면 객체 하나가 해제되지 않는다. 결과 값은 맞다. 반복문이 없으면 누수도 없다.

### 기대 동작

이전 레코드와 필드를 모두 해제한다.

### 재현

케이스: [`testset/defects/record_rebuild_release.avo`](../../testset/defects/record_rebuild_release.avo)

```avocet
struct State {
    items: [i64]
    tags: [i64]
}

test "rebuilding a record in a loop releases the old one" {
    let tags = [9]
    let mut state = State { items: [1], tags: tags }
    state.items.push(2)
    for i in 0..2 {
        state = State { items: state.items, tags: tags }
    }
    assert state.items == [1, 2]
}
```

```text
avocet test --offline testset/defects/record_rebuild_release.avo
```

```text
error: Cranelift JIT failed: avocet-rt memory audit failed in test 'rebuilding a record in a loop releases the old one': double_free=0, layout_mismatch=0, reclaimed_on_teardown=1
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

레코드를 다시 만들지 않고 바뀐 필드만 대입한다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
struct State {
    items: [i64]
    tags: [i64]
}

test "workaround" {
    let tags = [9]
    let mut state = State { items: [1], tags: tags }
    state.items.push(2)
    for i in 0..2 {
        state.tags = tags
    }
    assert state.items == [1, 2]
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 대입 대상의 필드를 읽어 새 레코드를 만들 때 메모리를 재사용하는 단계(`crates/avocet-mir/src/fbip.rs`)가 이전 필드의 참조를 줄이지 않는 것으로 보인다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 5: “Every object graph is acyclic, and reference counting reclaims it completely.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/record_rebuild_release.avo`](../../testset/defects/record_rebuild_release.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] 재사용하는 경로에서도 옮기지 않은 필드의 참조를 줄인다. `??`의 결과를 필드로 쓰는 변형도 회귀 사례에 넣는다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “rebuilding a record in a loop releases the old one” 통과 | 미실행 |
| 네이티브 메모리 | 케이스의 본문을 100만 번 반복하는 프로그램의 최대 메모리 | Debug와 Release에서 반복 횟수에 따라 늘지 않음 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
