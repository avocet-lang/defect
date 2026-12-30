# Hotfix: 필드에 정의하지 않은 타입을 써도 통과함

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S3` | 진단 항목: [`TYP-10`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

구조체 필드, enum 페이로드, 호출하지 않는 제네릭 함수에 정의하지 않은 타입 이름을 써도 통과한다. 매개변수, 반환 타입, `let`에서는 거부하지만 `E4002`가 아니라 `E4017`로 보고한다.

### 기대 동작

정의하지 않은 타입을 쓴 자리를 `E4002`로 거부한다.

### 재현

케이스: [`testset/defects/undefined_field_type.avo`](../../testset/defects/undefined_field_type.avo)

```avocet
struct Order {
    id: i64
    customer: Customer?
}

pub fn main() {
    println("ready")
}
```

```text
avocet test --offline testset/defects/undefined_field_type.avo
```

```text
test result: ok. 0 passed; 0 failed
```

거부해야 할 프로그램이 통과한다.

`run`은 케이스를 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | 통과 |
| `avocet test` (JIT) | 통과 |
| `avocet run` (Debug) | 정상 종료 |
| `avocet run --release` | 정상 종료 |

## 영향과 원인

- 영향받는 타깃: 타입 검사를 거치는 모든 타깃. WASM은 확인하지 않았다.
- 원인 판단(확인): `crates/avocet-hir/src/lower.rs`의 `resolve_type_kind`는 모듈을 붙인 이름(`lib.Zed`)만 정의 여부를 확인한다. 한 단어 이름은 어떤 정의에도 맞지 않으면 그대로 이름 있는 타입으로 돌려준다. 그 타입의 값을 만드는 코드가 있을 때만 뒤의 코드 생성 단계가 `E4017`을 낸다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Imports & Privacy: “An unresolved `use` is `E4002`” 정의하지 않은 타입 이름의 코드를 직접 정한 문장은 없다. 정의하지 않은 이름과 `lib.Zed`는 이미 `E4002`이므로 같은 코드를 기대 결과로 삼았다.

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/undefined_field_type.avo`](../../testset/defects/undefined_field_type.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] `resolve_type_kind`의 마지막 단계에서 선언한 타입, 타입 매개변수, 내장 타입 가운데 어느 것도 아니면 `E4002`를 내고 `Ty::Error`를 반환한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | `E4002`로 컴파일을 거부 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
