# Hotfix: 맵 항목에 좁은 정수의 옵션 값을 대입할 수 없음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`COL-4`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`{str: u8?}`의 항목에 `u8?` 값을 대입하면 `E4017`이 된다. `u16?`, `i32?`, `Result<u8, …>`도 같고, `m["a"]`를 `mut u8?` 매개변수에 넘길 때도 같다. `i64?`는 통과한다.

### 기대 동작

항목을 추가하거나 바꾼다.

### 재현

케이스: [`testset/defects/map_optional_entry_assignment.avo`](../../testset/defects/map_optional_entry_assignment.avo)

```avocet
test "a map entry stores a narrow optional" {
    let level: u8? = 7
    let mut levels: {str: u8?} = {"a": none}
    levels["b"] = level
    assert levels["b"] == Some(7)
}
```

```text
avocet test --offline testset/defects/map_optional_entry_assignment.avo
```

```text
test "a map entry stores a narrow optional" ... FAILED
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support this operation producing 'u8?' in this test yet.
  --> testset/defects/map_optional_entry_assignment.avo:4:5
   | levels["b"] = level
   = not supported by native code generation
  --> testset/defects/map_optional_entry_assignment.avo:1:1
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

값 타입을 `i64?`로 쓴다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
test "workaround" {
    let level: i64? = 7
    let mut levels: {str: i64?} = {"a": none}
    levels["b"] = level
    assert levels["b"] == Some(7)
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 맵 항목의 대입이 한 워드보다 좁은 페이로드의 옵션과 `Result`를 저장하는 경로를 갖추지 못한 것으로 보인다. 같은 맵을 리터럴로 만드는 것은 통과한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: Current backend limitations: “Map values support concrete types whose storage and release the native backends can describe: scalars of any width, strings, native records and tuples, enums, optionals, results” §3: “Assignment to a mutable map entry inserts or replaces the value using copy-on-write.”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/map_optional_entry_assignment.avo`](../../testset/defects/map_optional_entry_assignment.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] 맵 항목의 대입에 모든 폭의 옵션과 `Result`를 저장하는 경로를 넣고, `mut` 인자로 넘기는 경우도 함께 고친다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a map entry stores a narrow optional” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
