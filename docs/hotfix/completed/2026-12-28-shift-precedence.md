# Hotfix: 시프트가 덧셈보다 늦게 묶임

상태: `completed` | 담당: `Claude` | 작성일: `2026-12-28` | 완료일: `2026-12-30`

심각도: `S2` | 진단 항목: [`PAR-1`](../../checklist.md) | 대상: Avocet 0.1.7, Windows x86-64

## 문제

### 현재 동작

`1 + 2 << 3`을 `(1 + 2) << 3`으로 계산해 24를 낸다. 진단은 없다.

### 기대 동작

현재 동작인 24가 옳다. 등록할 때는 명세 0.4.21에 따라 `1 + (2 << 3)`으로 묶어 17이 된다고 보았으나, 컴파일러 저장소가 명세의 오류로 결정했다. 명세 0.4.23은 시프트가 덧셈과 뺄셈보다 나중에 묶인다고 적는다.

### 재현

케이스: [`testset/defects/shift_precedence.avo`](../../../testset/defects/shift_precedence.avo). 아래 코드와 출력은 기대값을 고치기 전의 것이다.

```avocet
fn header_size(base: i64, words: i64) -> i64 {
    return base + words << 3
}

test "shift binds tighter than addition" {
    assert header_size(1, 2) == 17
}

test "shift binds tighter than subtraction on its right" {
    assert 1 << 3 - 1 == 7
}
```

```text
avocet test --offline testset/defects/shift_precedence.avo
```

```text
test "shift binds tighter than addition" ... FAILED
test "shift binds tighter than subtraction on its right" ... FAILED
error[E3099]: Assertion failed in test "shift binds tighter than addition": assert header_size(1, 2) == 17.
  --> shift_precedence.avo:6:5
   | assert header_size(1, 2) == 17
   = assertion evaluated to false
error[E3099]: Assertion failed in test "shift binds tighter than subtraction on its right": assert 1 << 3 - 1 == 7.
  --> shift_precedence.avo:10:5
   | assert 1 << 3 - 1 == 7
   = assertion evaluated to false
```

케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet run` (Debug) | 단언 실패 |
| `avocet run --release` | 단언 실패 |

### 우회 방법

우회할 결함은 없다. 시프트를 먼저 계산하려면 괄호를 쓴다.

```avocet
test "explicit grouping" {
    assert 1 + (2 << 3) == 17
}
```

## 영향과 원인

- 영향받는 타깃: 구문 분석이므로 모든 타깃.
- 원인 판단(확인): `crates/avocet-parser/src/parser.rs`의 `peek_infix_op`가 `<<`와 `>>`에 55, `+`와 `-`에 60을 준다. **RFC-0022의 우선순위 표와 EBNF는 구현과 같고 명세와 반대다.** 컴파일러 저장소는 커밋 `206ceb6e`에서 명세를 고치기로 결정했다.
- 근거: 위 재현 결과와 컴파일러 소스. 소스 경로는 Avocet 컴파일러 저장소 기준이다.
- 등록 당시의 명세 근거(0.4.21): §4 산술: “shifts bind tighter than addition”.
- 현재 명세(0.4.23): “shifts bind less tightly than addition and subtraction (`1 + 2 << 3` is `24`)”.

## 범위

### 포함

- 명세에 맞춘 케이스 기대값의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../../spec.md)
- 기존 회귀 케이스: [`testset/defects/shift_precedence.avo`](../../../testset/defects/shift_precedence.avo)

## 수정 계획

1. [x] 원인이 소스와 일치하는지 다시 확인하고 다른 백엔드의 영향을 조사한다.
2. [x] RFC-0022에 맞춰 고친 명세를 반영하고 이 케이스의 기대값과 테스트 이름을 고친다.
3. [x] JIT, Debug, LLVM Release의 결과가 같은지 확인한다. WASM은 컴파일러 저장소에서 확인했다.
4. [x] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “shift binds less tightly than addition” 통과, “shift binds less tightly than subtraction on its right” 통과 | 통과 |
| 백엔드 일치 | 시프트·덧셈·비트·비교를 섞은 식을 JIT, Debug, LLVM Release로 실행 | 모두 명세의 우선순위대로 계산 | 통과 |
| 관련 회귀 | `avocet run --offline` | 기존 케이스 모두 통과 | 통과(케이스 92개) |

## 결과

- 컴파일러의 결함이 아니라 명세의 오류였다. 컴파일러는 바꾸지 않았다.
- 케이스의 기대값을 17과 7에서 24와 4로 고치고, 테스트 이름도 규칙에 맞게 바꿨다. 컴파일러 저장소의 케이스와 내용이 같다.
- 진단 목록의 `PAR-1`을 `통과`로 바꿨다.
