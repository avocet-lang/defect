# Hotfix: 레코드 필드를 변수에 다시 대입할 수 없음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`IMP-7`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

지역 레코드의 힙 타입 필드를 이미 있는 변수에 대입하는 `name = user.name`이 `E4017`이 된다. 리스트와 레코드 필드, 중첩 필드, `clone()`을 붙인 식도 같다. `let value = user.name`과 매개변수로 받은 레코드의 필드는 통과한다.

### 기대 동작

필드의 값을 변수에 대입한다.

### 재현

케이스: [`testset/defects/record_field_assignment.avo`](../../testset/defects/record_field_assignment.avo)

```avocet
struct User {
    name: str
}

test "a field is assigned to a variable" {
    let user = User { name: "kim" }
    let mut name = "none"
    name = user.name
    assert name == "kim"
}
```

```text
avocet test --offline testset/defects/record_field_assignment.avo
```

```text
test "a field is assigned to a variable" ... FAILED
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support this operation producing 'str' in this test yet.
  --> testset/defects/record_field_assignment.avo:8:5
   | name = user.name
   = not supported by native code generation
  --> testset/defects/record_field_assignment.avo:5:1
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

필드를 `let`으로 받은 뒤 대입한다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
struct User {
    name: str
}

test "workaround" {
    let user = User { name: "kim" }
    let mut name = "none"
    let value = user.name
    name = value
    assert name == "kim"
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 지역 레코드에서 필드를 읽는 동시에 대상의 이전 값을 해제하는 대입을 코드 생성이 지원하지 않는 것으로 보인다. 매개변수는 통과하므로 지역 레코드를 스택에 두는 단계(`crates/avocet-mir/src/escape.rs`)와의 조합을 먼저 조사한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §3 규칙 4: “Assigning, passing or storing a value (`let b = a`, an argument, a field, an element, `Some(a)`) shares one object and copies nothing.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/record_field_assignment.avo`](../../testset/defects/record_field_assignment.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] 필드 읽기를 대입의 오른쪽에서도 `let`과 같은 방식으로 낮춘다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a field is assigned to a variable” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
