# Hotfix: 리스트의 `min`과 `max`가 `NaN`을 전파하지 않음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S2` | 진단 항목: [`NUM-5`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`[1.0, nan, 2.0].min()`은 `1`, `max()`는 `2`를 반환한다. `[nan, 1.0].max()`는 `NaN`이므로 결과가 원소의 순서에 따라 달라진다.

### 기대 동작

두 값의 `min`, `max` 메서드처럼 `NaN`이 하나라도 있으면 `NaN`을 반환한다.

### 재현

케이스: [`testset/defects/list_min_max_nan.avo`](../../testset/defects/list_min_max_nan.avo)

```avocet
test "min propagates NaN" {
    let nan = 0.0 / 0.0
    let result = [1.0, nan, 2.0].min() ?? 0.0
    assert result != result
}

test "max propagates NaN" {
    let nan = 0.0 / 0.0
    let result = [1.0, nan, 2.0].max() ?? 0.0
    assert result != result
}
```

```text
avocet test --offline testset/defects/list_min_max_nan.avo
```

```text
test "min propagates NaN" ... FAILED
test "max propagates NaN" ... FAILED
error[E3099]: Assertion failed in test "min propagates NaN": assert result != result.
  --> testset/defects/list_min_max_nan.avo:4:5
   | assert result != result
   = assertion evaluated to false
error[E3099]: Assertion failed in test "max propagates NaN": assert result != result.
  --> testset/defects/list_min_max_nan.avo:10:5
   | assert result != result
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

`fold`에서 숫자 메서드를 쓴다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
test "workaround" {
    let nan = 0.0 / 0.0
    let values = [1.0, nan, 2.0]
    let result = values.fold(values[0], |low, value| low.min(value))
    assert result != result
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(확인): 리스트의 `min`과 `max`를 `x < best` 비교로 낮춘다(`crates/avocet-hir/src/lower/core_methods.rs`). `NaN`과의 비교는 항상 거짓이므로 중간의 `NaN`을 건너뛴다. 첫 원소가 `NaN`이면 바뀌지 않고 남는다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §4: “Floating `min` and `max` propagate NaN; when both operands are zero, `min` returns negative zero and `max` returns positive zero regardless of operand order.” 이 문장은 숫자 메서드의 설명에 있고 리스트 메서드를 따로 언급하지 않는다. 리스트가 다른 규칙을 따르도록 의도했다면 명세에 적고 케이스를 고친다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/list_min_max_nan.avo`](../../testset/defects/list_min_max_nan.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 실수 원소는 비교 대신 숫자 메서드의 `min`, `max` 연산으로 낮춘다. 부호 있는 0의 순서도 함께 확인한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “min propagates NaN” 통과, “max propagates NaN” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
