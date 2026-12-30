# Hotfix: `async` 함수의 `defer`에서 힙 값을 변수로 받을 수 없음

상태: `draft` | 담당: `미정` | 작성일: `2026-12-30`

심각도: `S4` | 진단 항목: [`ASY-3`](../checklist.md) | 대상: Avocet 0.1.7(커밋 `0177e347`), Linux x86-64

## 문제

### 현재 동작

`async` 함수의 `defer` 안에서 `for name in names`로 문자열을 순회하면 `E4017`이 된다. `match`로 받은 값과 컬렉션 메서드도 같다. 원소가 `i64`이거나 함수가 `async`가 아니면 통과한다.

### 기대 동작

중단점 뒤에 실행되는 `defer`도 일반 함수와 같이 동작한다.

### 재현

케이스: [`testset/defects/async_defer_heap_binding.avo`](../../testset/defects/async_defer_heap_binding.avo)

```avocet
async fn finish(names: [str], log: mut [str]) {
    defer {
        for name in names {
            log.push(name)
        }
    }
    await task.sleep_ms(1)
}

test "a deferred loop binds strings after a suspension" {
    let mut log: [str] = []
    await finish(["a", "b"], log)
    assert log == ["a", "b"]
}
```

```text
avocet test --offline testset/defects/async_defer_heap_binding.avo
```

```text
error: Cranelift JIT failed: native code generation does not support this operation producing 'str' in 'finish' yet
```

`avocet check`는 위치를 함께 보고한다.

```text
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support this operation producing 'str' in this body yet.
  --> testset/defects/async_defer_heap_binding.avo:3:9
   | for name in names {
   = not supported by native code generation
  --> testset/defects/async_defer_heap_binding.avo:1:10
   = in this body
error[E4017]: Native code for 'x86_64-unknown-linux-gnu' does not support the call 'finish' in this body yet.
  --> testset/defects/async_defer_heap_binding.avo:12:11
   | await finish(["a", "b"], log)
   = not supported by native code generation
  --> testset/defects/async_defer_heap_binding.avo:10:1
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

원소를 변수로 받지 않고 인덱스로 읽는다. 다음 코드는 같은 컴파일러의 JIT, Debug, LLVM Release에서 통과한다.

```avocet
async fn finish(names: [str], log: mut [str]) {
    defer {
        for i in 0..names.len {
            log.push(names[i])
        }
    }
    await task.sleep_ms(1)
}

test "workaround" {
    let mut log: [str] = []
    await finish(["a", "b"], log)
    assert log == ["a", "b"]
}
```

## 영향과 원인

- 영향받는 타깃: 위 표에서 확인한 네이티브 경로. WASM은 확인하지 않았다.
- 원인 판단(가설): 중단점을 넘는 `defer` 본문의 지역 변수를 코루틴 프레임에 둘 때 해제가 필요한 타입을 지원하지 않는 것으로 보인다. `crates/avocet-mir/src/async_lower.rs`와 `codegen_support.rs`의 `in_defer` 처리를 먼저 조사한다.
- 근거: 위 재현 결과. 소스에서 원인을 끝까지 추적하지는 않았다. 소스 경로는 Avocet 컴파일러 저장소의 커밋 `0177e347` 기준이다.
- 명세 근거: §6.1: “The native backend generates a coroutine frame for every type that a synchronous native function supports” §6.1: “`defer <expr|block>` runs in LIFO order on scope exit (normal return, `?` error propagation, or task cancellation).”

## 범위

### 포함

- 위 증상의 수정과 회귀 케이스 통과.

### 제외

- 이 문서에 적지 않은 새 문법이나 의미론의 추가.

## 관련 계약과 설계

- 명세: [`docs/spec.md`](../spec.md)
- 기존 회귀 케이스: [`testset/defects/async_defer_heap_binding.avo`](../../testset/defects/async_defer_heap_binding.avo)

## 수정 계획

1. [ ] 가설로 적은 원인을 디버거나 중간 표현 출력으로 확인하고 다른 백엔드의 영향을 조사한다.
2. [ ] `defer` 본문의 지역 변수도 다른 지역 변수와 같이 프레임에 두고 본문이 끝날 때 해제한다. 취소로 끝나는 경우도 확인한다.
3. [ ] JIT, Debug, LLVM Release, WASM의 결과가 같은지 확인한다.
4. [ ] 관련 문서와 이 계획의 결과를 갱신한다.

## 검증 및 완료 조건

| 확인 항목 | 명령 또는 근거 | 완료 기준 | 결과 |
| --- | --- | --- | --- |
| 재현 사례 | `avocet run --offline -- testset/defects` | 컴파일 성공, “a deferred loop binds strings after a suspension” 통과 | 미실행 |
| 관련 회귀 | `avocet run --offline`과 컴파일러 저장소의 테스트 | 기존 케이스 모두 통과 | 미실행 |

## 결과

구현 전이다.
