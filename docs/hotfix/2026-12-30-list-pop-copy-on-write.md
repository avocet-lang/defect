# Hotfix: `pop`과 `remove`가 같은 리스트를 가진 다른 변수까지 바꿈

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S2` | 진단 항목: [`OWN-1`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`let mut copy = original` 뒤에 `copy.pop()`이나 `copy.remove(0)`을 하면 `original`도 짧아진다. 같은 함수에서 `original`을 나중에 읽을 때 나타난다. `push`, `insert`, 원소 대입은 정상이다.

### 기대 동작

`copy`만 바뀌고 `original`은 그대로다.

### 재현

케이스: [`testset/defects/list_pop_copy_on_write.avo`](../../testset/defects/list_pop_copy_on_write.avo)

```avocet
test "pop keeps the other binding" {
    let original = [1, 2]
    let mut copy = original
    copy.pop()
    assert original == [1, 2]
    assert copy == [1]
}

test "remove keeps the other binding" {
    let original = [1, 2]
    let mut copy = original
    copy.remove(0)
    assert original == [1, 2]
    assert copy == [2]
}
```

```text
avocet test --offline testset/defects/list_pop_copy_on_write.avo
```

```text
test "pop keeps the other binding" ... FAILED
test "remove keeps the other binding" ... FAILED
error[E3099]: Assertion failed in test "pop keeps the other binding": assert original == [1, 2].
  --> testset/defects/list_pop_copy_on_write.avo:5:5
   | assert original == [1, 2]
   = assertion evaluated to false
error[E3099]: Assertion failed in test "remove keeps the other binding": assert original == [1, 2].
  --> testset/defects/list_pop_copy_on_write.avo:13:5
   | assert original == [1, 2]
   = assertion evaluated to false
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 단언 실패(`E3099`) |
| `avocet run` (Debug) | 단언 실패(종료 코드 101) |
| `avocet run --release` | 단언 실패(종료 코드 101) |

### 우회 방법

복사본을 다른 함수 안에서 바꾼다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
fn without_last(values: [i64]) -> [i64] {
    let mut copy = values
    copy.pop()
    return copy
}

test "workaround" {
    let original = [1, 2]
    let copy = without_last(original)
    assert original == [1, 2]
    assert copy == [1]
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 두 메서드는 내부에서 `__pop`과 `__remove`로 바뀌지만(`crates/avocet-hir/src/lower/core_methods.rs`), 참조 증감을 생략해도 되는지 판단하는 `crates/avocet-mir/src/fbip.rs`의 `rvalue_is_safe_for_rc_elision`은 `push`, `insert`, `set`, `remove`, `clear`만 변경 메서드로 본다. 그래서 `copy`의 참조를 생략하고, 실행 시점에는 리스트를 공유하지 않는 것으로 보여 복사 없이 바꾼다. 같은 파일의 `rvalue_invalidates_borrow_source`에도 두 이름이 없다.
- 근거: 위 재현 결과와 시험 수정. 컴파일러 사본의 두 목록에 `__pop`과 `__remove`를 넣자 케이스가 통과했다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Core Library: “List `push`, `pop`, `insert`, `remove` and `clear` mutate their receiver with copy-on-write.” §3 규칙 4: “An in-place update reaches only the binding it names.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/list_pop_copy_on_write.avo`](../../testset/defects/list_pop_copy_on_write.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 변경 메서드의 목록을 한곳(`crates/avocet-mir/src/mir.rs`에 이미 `__pop`과 `__remove`를 담은 목록이 있다)에서 가져와 쓰도록 고친다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “pop keeps the other binding” 통과, “remove keeps the other binding” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
