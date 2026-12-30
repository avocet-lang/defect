# Hotfix: 리스트 리터럴에 `reversed()`나 `slice()`를 쓰면 해제된 원소를 읽음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`OWN-7`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

원소가 힙 값인 리스트 리터럴에 `reversed()`나 `slice()`를 적용하고 그 결과에서 `last`, `first`, `get`, `find`로 원소를 꺼내면, 꺼낸 원소가 이미 해제되어 있다. 프로그램이 비정상 종료하거나 다른 값을 읽는다. 원본이 함수의 반환값이나 매개변수이면 정상이다.

### 기대 동작

꺼낸 원소는 중간 리스트가 해제된 뒤에도 유효하다.

### 재현

케이스: [`testset/defects/list_literal_reversed_release.avo`](../../testset/defects/list_literal_reversed_release.avo)

```avocet
fn last_row() -> [i64]? {
    return [[4], [5]].reversed().last()
}

test "a row outlives its reversed list" {
    let row = last_row()
    let other = [[7], [8], [9]]
    assert row == Some([4])
    assert other.len == 3
}
```

```text
avocet test --offline testset/defects/list_literal_reversed_release.avo
```

아무것도 출력하지 않고 signal 11로 종료한다.

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 비정상 종료(signal 11) |
| `avocet run` (Debug) | 비정상 종료(signal 11) |
| `avocet run --release` | 단언 실패(종료 코드 101) |

### 우회 방법

원본을 함수의 반환값으로 받는다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn rows() -> [[i64]] {
    return [[4], [5]]
}

fn last_row() -> [i64]? {
    return rows().reversed().last()
}

test "workaround" {
    let row = last_row()
    let other = [[7], [8], [9]]
    assert row == Some([4])
    assert other.len == 3
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 중간 리스트가 원소의 참조를 늘리지 않은 채 원본 리터럴이 먼저 해제되는 것으로 보인다. 원본이 함수의 반환값이면 정상이므로, 리터럴의 소유권을 넘기거나 참조 증감을 생략하는 단계(`crates/avocet-mir/src/fbip.rs`, `escape.rs`)와 `crates/avocet-codegen-cranelift/src/support/ownership.rs`의 `avocet_list_reversed` 호출을 먼저 조사한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 5: “Every object graph is acyclic, and reference counting reclaims it completely.” 해제는 마지막 참조가 사라진 뒤에만 일어나야 한다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/list_literal_reversed_release.avo`](../../testset/defects/list_literal_reversed_release.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] `reversed()`와 `slice()`가 돌려주는 리스트가 원소의 참조를 갖게 하거나, 원본 리터럴의 해제를 그 뒤로 미룬다. `last`, `first`, `get`, `find`를 모두 회귀 사례에 넣는다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a row outlives its reversed list” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
