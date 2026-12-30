# Hotfix: 표준 라이브러리의 레코드를 `==`로 비교할 수 없음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`COL-3`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`Url`, `JsonError`, `ProcessOutput`을 비교하면 `E4001`로 거부한다. `Duration`과 `Instant`는 통과한다.

### 기대 동작

공개 필드만 가진 표준 레코드도 다른 레코드처럼 구조적으로 비교한다.

### 재현

케이스: [`testset/defects/std_record_equality.avo`](../../testset/defects/std_record_equality.avo)

```avocet
use std.url

test "standard library records compare" {
    let first = url.parse("http://example.com/a")
    match first {
        Ok(link) => {
            let copy = link
            assert copy == link
        }
        Err(_) => {
            assert false
        }
    }
}
```

```text
avocet test --offline testset/defects/std_record_equality.avo
```

```text
test "standard library records compare" ... FAILED
error[E4001]: Equality operator '==' is not supported: type 'std.url.Url' does not support value equality.
  --> testset/defects/std_record_equality.avo:8:20
   | assert copy == link
   = type 'std.url.Url' does not support value equality
```

`run`은 케이스의 테스트 본문을 `main`으로 옮겨 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | `E4001` |
| `avocet test` (JIT) | `E4001` |
| `avocet run` (Debug) | `E4001` |
| `avocet run --release` | `E4001` |

### 우회 방법

필요한 필드를 하나씩 비교한다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
use std.url

test "workaround" {
    let first = url.parse("http://example.com/a")
    match first {
        Ok(link) => {
            let copy = link
            assert copy.host == link.host and copy.path == link.path
        }
        Err(_) => {
            assert false
        }
    }
}
```

## 영향과 원인

- 영향받는 타깃: 타입 검사를 거치는 모든 타깃. WASM은 확인하지 않았다.
- 원인 판단(확인): 비교할 수 있는지 판단하는 `equality_type_definitions`(`crates/avocet-hir/src/lower.rs`)는 사용자가 선언한 타입과 가져온 모듈의 타입만 모은다. 표준 레코드의 정의는 `uses_url` 같은 표시로 따로 추가하므로 이 목록에 없다.
- 근거: 위 재현 결과와 시험 수정. 컴파일러 사본의 목록에 세 타입의 정의를 넣자 케이스가 통과했다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §4: “Structural equality (`==`, `!=`) applies recursively to records, tuples, enums (when every variant's payload is comparable), optionals, `Result`, lists, maps” 표준 레코드를 제외한다는 문장은 없다. 비교를 막는 것이 의도라면 명세에 적고 케이스를 거부 사례로 바꾼다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/std_record_equality.avo`](../../testset/defects/std_record_equality.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 표준 레코드의 정의를 비교 대상 목록에 넣는다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “standard library records compare” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
