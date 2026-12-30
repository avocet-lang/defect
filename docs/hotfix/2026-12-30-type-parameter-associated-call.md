# Hotfix: 타입 매개변수를 통한 연관 함수 호출의 진단이 잘못됨

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S5` | 진단 항목: [`GEN-6`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

제네릭 함수에서 `P.origin()`을 호출하면 `E4002`로 거부하고 `P`를 정의하지 않은 이름이라고 보고한다. `P`는 선언한 타입 매개변수다.

### 기대 동작

타입 매개변수를 통해서는 연관 함수를 호출할 수 없다고 `E4008`로 보고한다.

### 재현

케이스: [`testset/defects/type_parameter_associated_call.avo`](../../testset/defects/type_parameter_associated_call.avo)

```avocet
struct Point {
    x: i64
}

impl Point {
    fn origin() -> i64 {
        return 0
    }
}

fn start<P>(point: P) -> i64 {
    return P.origin()
}

pub fn main() {
    println(start(Point { x: 1 }))
}
```

```text
avocet test --offline testset/defects/type_parameter_associated_call.avo
```

```text
error[E4002]: Undefined symbol 'P'.
  --> testset/defects/type_parameter_associated_call.avo:12:12
   | return P.origin()
   = 'P' is not defined in this scope
```

`run`은 케이스를 네이티브로 실행한 결과다.

| 명령 | 결과 |
| --- | --- |
| `avocet check` | `E4002` |
| `avocet test` (JIT) | `E4002` |
| `avocet run` (Debug) | `E4002` |
| `avocet run --release` | `E4002` |

## 영향과 원인

- 영향받는 타깃: 타입 검사를 거치는 모든 타깃. WASM은 확인하지 않았다.
- 원인 판단(확인): 호출 대상의 이름을 찾을 때 타입 매개변수를 확인하지 않는다. `P`를 값으로 찾다가 실패해 일반적인 정의 없음 진단(`crates/avocet-hir/src/lower.rs`)을 낸다.
- 근거: 위 재현 결과와 소스 확인. 수정해서 확인하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §2 Package Modules and Exports: “and a call through a type parameter are `E4008`”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/type_parameter_associated_call.avo`](../../testset/defects/type_parameter_associated_call.avo)

## 수정 계획

1. [ ] 확인한 원인이 다른 백엔드와 비슷한 구문에도 영향을 주는지 조사한다.
2. [ ] 연관 함수의 대상을 찾을 때 현재 범위의 타입 매개변수를 먼저 확인하고 `E4008`을 낸다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | `E4008`로 컴파일을 거부 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
