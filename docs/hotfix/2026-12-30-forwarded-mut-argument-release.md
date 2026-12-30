# Hotfix: `mut` 매개변수에 대입한 리스트가 먼저 해제됨

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S1` | 진단 항목: [`OWN-7`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`fn put(target: mut [i64], source: [i64]) { target = source }`처럼 받은 리스트를 `mut` 매개변수에 대입하는 함수가 있을 때, 다른 함수가 자신이 만든 리스트를 `source`로 넘기면 그 리스트가 대입 뒤에 해제된다. 이후 할당이 같은 메모리를 다시 써서 값이 바뀌거나 프로그램이 비정상 종료한다. 케이스는 리스트를 레코드에 담아 넘기고, 대상도 튜플 안의 레코드 필드로 넘긴다.

### 기대 동작

대입한 리스트는 대상 변수가 사는 동안 유효하다.

### 재현

케이스: [`testset/defects/forwarded_mut_argument_release.avo`](../../testset/defects/forwarded_mut_argument_release.avo)

```avocet
struct Source {
    items: [i64]
}

struct Target {
    items: [i64]
}

fn copy_items(target: mut [i64], source: Source) {
    target = source.items
}

fn update(state: mut (i64, Target)) {
    copy_items(state.1.items, Source { items: [7] })
}

test "a forwarded mut argument keeps the assigned list" {
    let mut state = (1, Target { items: [1, 2] })
    update(state)
    let other = [5, 5, 5]
    assert state.1.items == [7]
    assert other.len == 3
}
```

```text
avocet test --offline testset/defects/forwarded_mut_argument_release.avo
```

```text
test "a forwarded mut argument keeps the assigned list" ... FAILED
error[E3099]: Assertion failed in test "a forwarded mut argument keeps the assigned list": assert other.len == 3.
  --> testset/defects/forwarded_mut_argument_release.avo:22:5
   | assert other.len == 3
   = assertion evaluated to false
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 단언 실패(`E3099`) |
| `avocet run` (Debug) | 비정상 종료(signal 6) |
| `avocet run --release` | 단언 실패(종료 코드 101) |

더 작은 변형도 확인했다. 아래 표의 변형은 레코드 없이 `[i64]`만 쓰는 `put`을 부르고, 이어서 같은 크기의 리스트를 만들어 메모리를 다시 쓰게 한다. JIT와 Debug에서는 드러나지 않고 LLVM Release에서만 실패한다.

| 변형 | JIT | Debug | Release |
| --- | --- | --- | --- |
| `update(items: mut [i64])`가 `put(items, [7])`을 호출 | 통과 | 통과 | 단언 실패 |
| `update()`가 지역 변수에 `put(items, [7])`을 하고 반환 | 통과 | 통과 | 단언 실패 |
| `main`이 `put(items, [7])`을 직접 호출 | 통과 | 통과 | 통과 |
| `main`이 만든 리스트를 `update`가 받아 `put`에 전달 | 통과 | 통과 | 통과 |

### 우회 방법

`mut` 매개변수 대신 반환값으로 리스트를 돌려받는다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
struct Source {
    items: [i64]
}

struct Target {
    items: [i64]
}

fn copied(source: Source) -> [i64] {
    return source.items
}

fn update(state: mut (i64, Target)) {
    state.1.items = copied(Source { items: [7] })
}

test "workaround" {
    let mut state = (1, Target { items: [1, 2] })
    update(state)
    let other = [5, 5, 5]
    assert state.1.items == [7]
    assert other.len == 3
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 호출한 함수가 `source`를 빌려준 것으로 처리해 호출 뒤에 해제하고, 호출된 함수의 대입은 참조를 늘리지 않는 것으로 보인다. 매개변수의 소유 방식을 정하는 분석과 참조 증감 생략(`crates/avocet-mir/src/fbip.rs`의 `rvalue_is_safe_for_rc_elision`)을 먼저 조사한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 4: “Assigning, passing or storing a value (`let b = a`, an argument, a field, an element, `Some(a)`) shares one object and copies nothing.” §3 규칙 5: “Every object graph is acyclic, and reference counting reclaims it completely.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/forwarded_mut_argument_release.avo`](../../testset/defects/forwarded_mut_argument_release.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] `mut` 매개변수에 대입하는 값은 참조를 늘리거나 소유권을 넘겨받게 한다. 위 표의 변형을 LLVM Release에서도 실행하는 회귀 사례로 넣는다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a forwarded mut argument keeps the assigned list” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
