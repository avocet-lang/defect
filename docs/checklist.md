# Avocet 컴파일러 결함 진단 목록

컴파일러의 공격면을 분야별로 나누고, 분야마다 결함이 생기기 쉬운 지점과 확인 방법을 정한 목록이다. 결함 탐색은 이 목록을 따라 진행하고 결과를 상태 열에 기록한다.

- 판정 기준: [Avocet 명세](spec.md)
- 대상: Avocet 0.1.7, Windows x86-64
- 재확인: 2026-12-30, 같은 날의 컴파일러 빌드, Linux x86-64
- 2차 진단: 2026-12-30, Avocet 0.1.7(커밋 `0177e347`), Linux x86-64. 결함 24개를 새로 확인했다
- 재현 코드: [`testset/defects/`](../testset/defects/)
- 결함별 문서: [진행 중](hotfix/README.md), [완료](hotfix/completed/README.md)

## 진단 원칙

1. **명세 문장에서 출발한다.** 명세의 보장을 하나 고르고 그 보장을 깨는 가장 작은 프로그램을 쓴다.
2. **경계를 노린다.** 타입의 최솟값·최댓값, 빈 컬렉션, 0, NaN, 폭이 좁은 타입, 중첩 깊이를 바꾼다.
3. **경로를 바꿔 비교한다.** 같은 의미를 다른 문법, 타입, 백엔드(JIT, Debug, Release)로 표현하고 결과를 비교한다.
4. **거부해야 할 프로그램도 넣는다.** 잘못된 코드를 통과시키는 것도 결함이다.
5. **결함과 제한을 구분한다.** 명세가 정하지 않았거나 제한으로 적은 동작은 결함으로 세지 않는다. 명세가 약속했지만 구현하지 않은 기능은 결함이다.
6. **원인 단위로 센다.** 증상이 여럿이라도 원인이 같으면 결함 하나로 기록한다.

## 심각도

| 등급 | 기준 |
| --- | --- |
| S1 | 메모리 안전성 위반, 컴파일러나 프로그램의 비정상 종료·무한 실행 |
| S2 | 진단 없이 잘못된 결과를 냄 |
| S3 | 잘못된 프로그램을 통과시킴 |
| S4 | 올바른 프로그램을 거부함 |
| S5 | 진단의 코드·위치·내용이 잘못됨 |

## 상태

| 표시 | 뜻 |
| --- | --- |
| 의심 | 이상 동작을 관찰했으며 최소 재현과 명세 대조가 남음 |
| 확인 | 최소 재현과 명세 근거를 갖춘 결함 |
| 해결 | 확인한 결함을 컴파일러에서 고쳤고 재현 코드가 기대대로 동작함 |
| 통과 | 시도한 범위에서 명세대로 동작함 |
| 보류 | 명세가 불명확하거나 제한 사항이라 결함으로 세지 않음 |
| 미검사 | 아직 시도하지 않음 |

한 항목에 고친 결함과 남은 결함이 함께 있으면 “확인”을 먼저 적고 “해결”을 이어 적는다.

## 1. 어휘 분석 (LEX)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| LEX-1 | 숫자 리터럴 | 밑줄, 16·8·2진수, 지수 표기 | 통과 |
| LEX-2 | 문자열 이스케이프 | `\x80`, 서로게이트, 7자리 `\u{}`, 빈 `\u{}` | 통과 |
| LEX-3 | 보간 | 중첩 문자열, `if`·`match` 식, `{{`와 `}}` | 통과 |
| LEX-4 | 붙여 쓴 연산자 토큰 | 타입 자리의 `??`, `>>`, `>>=` | 해결: [double_optional_type](hotfix/completed/2026-12-28-double-optional-type.md) |
| LEX-5 | 주석·shebang·BOM | 중첩 블록 주석, 닫히지 않은 주석, CRLF | 통과(닫히지 않은 주석, 중첩 주석). shebang, BOM, CRLF는 미검사 |

## 2. 구문 분석 (PAR)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| PAR-1 | 연산자 우선순위 | 시프트·덧셈·비트·비교를 괄호 없이 섞음 | 통과. 시프트와 덧셈의 순서는 명세의 오류로 결론 남: [shift_precedence](hotfix/completed/2026-12-28-shift-precedence.md) |
| PAR-2 | 블록과 맵 리터럴 구분 | 음수, 괄호, 호출, 필드로 시작하는 키 | 해결: [map_literal_first_key](hotfix/completed/2026-12-28-map-literal-first-key.md), [struct_literal_in_condition_call](hotfix/completed/2026-12-28-struct-literal-in-condition-call.md) |
| PAR-3 | 줄바꿈 처리 | 줄 첫머리의 `-`, `(`, `[`, `.` | 통과 |
| PAR-4 | 제네릭 `<`와 비교 `<` 구분 | `f(a < b, c > d)` | 해결: [comparison_parsed_as_generic_call](hotfix/completed/2026-12-28-comparison-parsed-as-generic-call.md) |
| PAR-5 | 깊은 중첩 | 괄호, 단항 연산자, 블록 수천 겹 | 해결: [deep_block_nesting](hotfix/completed/2026-12-28-deep-block-nesting.md) |

## 3. 타입 검사와 추론 (TYP)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| TYP-1 | 기대 타입의 전파 | 폭이 좁은 타입에 `~`, `&`, `<<` 식을 대입, `if` 분기 안의 클로저 | 확인: [if_branch_closure_result](hotfix/2026-12-30-if-branch-closure-result.md). 해결: [bitwise_literal_expected_type](hotfix/completed/2026-12-28-bitwise-literal-expected-type.md) |
| TYP-2 | `T`에서 `T?`로의 변환 | `u8?`, `f32?` 자리에 리터럴, 표준 함수의 인자 | 확인: [process_run_input_literal](hotfix/2026-12-30-process-run-input-literal.md). 해결: [result_optional_payload](hotfix/completed/2026-12-28-result-optional-payload.md), [nested_optional_wrapping](hotfix/completed/2026-12-28-nested-optional-wrapping.md), [optional_slot_expected_type](hotfix/completed/2026-12-28-optional-slot-expected-type.md) |
| TYP-3 | 리터럴의 범위 검사 | 선언, 필드, 기본값, 인자, 패턴 | 해결: [pattern_literal_range](hotfix/completed/2026-12-28-pattern-literal-range.md) |
| TYP-4 | 단항 연산의 피연산자 타입 | 부호 없는 정수의 `-` | 보류: 0이 아닌 값은 `E3021`로 트랩하며 정적 거부는 명세에 없음 |
| TYP-5 | 피연산자 순서에 따른 차이 | `a == 5`와 `5 == a` | 보류: 리터럴이 오른쪽 피연산자의 타입을 따르는지 명세가 정하지 않음 |
| TYP-6 | 늦은 추론 | `none`, `[]`, `{:}`의 타입을 뒤에서 결정, 정해지기 전에 읽기 | 확인: [open_binding_read_before_assignment](hotfix/2026-12-30-open-binding-read-before-assignment.md). 메서드 인자로 타입을 정하는 경우는 보류: 명세가 추론 근거로 열거하지 않음 |
| TYP-7 | 중복 선언 | 함수, 필드, 분기, 매개변수, 타입 매개변수, 패턴 이름 | 보류: 패턴 이름의 중복을 명세가 정하지 않음 |
| TYP-8 | 크기가 무한한 타입 | 자신을 직접 담는 레코드 | 보류: 값을 만들 수 없는 타입의 선언을 명세가 금지하지 않음 |
| TYP-9 | `()` 타입 | `-> ()` 함수에서 `return ()` | 해결: [unit_return_value](hotfix/completed/2026-12-28-unit-return-value.md) |
| TYP-10 | 정의하지 않은 타입 | 필드, enum 페이로드, 매개변수, 반환 타입, 호출하지 않는 제네릭 함수 | 확인: [undefined_field_type](hotfix/2026-12-30-undefined-field-type.md) |

## 4. 숫자 연산 (NUM)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| NUM-1 | 정수 산술의 범위 검사 | 폭마다 최솟값·최댓값에서 사칙연산, 부호 반전, `abs` | 통과 |
| NUM-2 | 정수 간 변환 | 부호와 폭을 바꾸는 변환 | 통과 |
| NUM-3 | 실수에서 정수로 변환 | 범위 밖, NaN, 무한대 | 해결: [float_to_i64_range](hotfix/completed/2026-12-28-float-to-i64-range.md) |
| NUM-4 | 시프트 횟수 | 음수, 폭 이상, 좁은 폭 | 통과 |
| NUM-5 | 실수 메서드 | NaN, 부호 있는 0, `clamp` 경계, 리스트의 `min`과 `max` | 확인: [list_min_max_nan](hotfix/2026-12-30-list-min-max-nan.md). 두 값의 메서드는 통과 |
| NUM-6 | 숫자 메서드의 타입별 지원 | 모든 폭에서 `to_str`, `min`, `max` | 해결: [u64_to_str](hotfix/completed/2026-12-28-u64-to-str.md) |
| NUM-7 | 정수에서 실수로 변환 | `u64`에서 `f32`로 이중 반올림 | 통과 |
| NUM-8 | 서식 지정자 | 폭, 채움, 부호, 진법, 지수 | 통과 |

## 5. 상수 평가 (CST)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| CST-1 | 컴파일 시점 오류 | 오버플로, 0 나눗셈, 시프트, `clamp` | 통과 |
| CST-2 | 상수의 순환 참조 | `A = B`, `B = A` | 해결: [const_cycle](hotfix/completed/2026-12-28-const-cycle.md) |
| CST-3 | 상수와 실행 시점의 일치 | 같은 식을 `const`와 `let`으로 계산 | 통과(정수, 실수) |
| CST-4 | 선언 순서 | 뒤에 선언한 상수를 앞에서 참조 | 해결: [const_forward_reference](hotfix/completed/2026-12-28-const-forward-reference.md) |

## 6. 패턴과 제어 흐름 (PAT)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| PAT-1 | 완전성 검사 | 중첩, 가드, 튜플, `Result<T?, E>` | 통과 |
| PAT-2 | 실패할 수 있는 패턴 | `let`과 `for`에 `Some(v)`, 리터럴 | 보류: `let`은 `E4012`로 거부함. `for`는 맞지 않는 원소를 건너뛰며 명세에 규칙이 없음 |
| PAT-3 | 정수 범위 반복 | 타입 경계 근처, 큰 간격, 부호 없는 타입 | 통과 |
| PAT-4 | `defer` | LIFO 순서, `defer` 안의 `return` | 확인: [defer_return_release](hotfix/2026-12-30-defer-return-release.md). LIFO 순서는 통과. `defer` 안의 `return`이 어느 값을 반환하는지는 보류: 명세에 없음 |
| PAT-5 | 반환 누락 | `if`, `while`, `for`로만 반환 | 통과 |

## 7. 값 의미론과 소유권 (OWN)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| OWN-1 | 쓰기 시 복사 | 리스트, 맵, 튜플, 레코드의 중첩 갱신, 리스트의 변경 메서드 | 확인: [list_pop_copy_on_write](hotfix/2026-12-30-list-pop-copy-on-write.md). 맵, 튜플, 레코드와 리스트의 `push`, `insert`, 원소 대입은 통과 |
| OWN-2 | 배타적 가변 접근 | 같은 변수, 겹치는 필드와 원소 | 통과 |
| OWN-3 | 불변 바인딩의 변경 | 불변 값에 대입, 필드 갱신, 변경 메서드 | 해결: [immutable_list_mutation](hotfix/completed/2026-12-28-immutable-list-mutation.md) |
| OWN-4 | 순회 중 원본 변경 | 어댑터의 클로저가 원본을 비우거나 재대입 | 해결: [predicate_source_mutation](hotfix/completed/2026-12-28-predicate-source-mutation.md) |
| OWN-5 | 자기 참조 대입 | `a[0] = a[1]`, `a.next = Some(a)` | 통과 |
| OWN-6 | 해제 재귀 | 매우 긴 연결 구조의 해제 | 통과(노드 100만 개). 클로저 사슬은 컴파일러 저장소의 기존 계획에 있음 |
| OWN-7 | 해제 시점 | 임시 리스트의 원소, `mut` 인자에 대입한 값, 반복문 안의 재생성, `fold`의 중간 상태. `avocet test`의 메모리 검사와 반복 실행의 최대 메모리로 확인 | 확인: [list_literal_reversed_release](hotfix/2026-12-30-list-literal-reversed-release.md), [forwarded_mut_argument_release](hotfix/2026-12-30-forwarded-mut-argument-release.md), [record_rebuild_release](hotfix/2026-12-30-record-rebuild-release.md), [fold_none_initial_release](hotfix/2026-12-30-fold-none-initial-release.md) |

## 8. 평가 순서 (EVO)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| EVO-1 | 피연산자와 인자 | 뒤 피연산자가 앞 변수를 바꿈 | 통과 |
| EVO-2 | 복합 대입 | 우변이 대상을 바꾸거나 제거함 | 통과 |
| EVO-3 | 단축 평가 | `and`, `or`, `??`의 오른쪽 | 통과 |
| EVO-4 | 변경 메서드의 수신자 | `xs.insert(xs.len, { xs.push(9) 5 })` | 통과 |

## 9. 컬렉션 (COL)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| COL-1 | 경계 | 음수·길이 위치의 읽기, 쓰기, 삽입, 제거 | 통과 |
| COL-2 | 원소 타입별 메서드 | `sorted`를 `bool`과 모든 숫자 폭에 적용 | 해결: [sorted_element_types](hotfix/completed/2026-12-28-sorted-element-types.md) |
| COL-3 | 구조적 동등성 | 레코드, 튜플, 옵션의 `contains`, `index_of`, 맵과 표준 레코드의 `==` | 확인: [map_generic_record_equality](hotfix/2026-12-30-map-generic-record-equality.md), [std_record_equality](hotfix/2026-12-30-std-record-equality.md). 해결: [contains_structural_equality](hotfix/completed/2026-12-28-contains-structural-equality.md) |
| COL-4 | 맵 | 키 종류, 옵션 값, 동등 비교, 반복 스냅샷 | 확인: [map_optional_entry_assignment](hotfix/2026-12-30-map-optional-entry-assignment.md). 키 종류와 반복 스냅샷은 통과. 동등 비교는 COL-3 |
| COL-5 | 대량 데이터 | 리스트·맵 100만 개, 정렬의 최악 입력 | 통과(100만 개 정렬) |

## 10. 계약과 불변식 (CON)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| CON-1 | 불변식 검사 시점 | 생성, 필드 대입, 원소·맵 경유, `mut` 인자 | 통과 |
| CON-2 | 간접 변경 | 불변식이 있는 필드에 `push`, 중첩 필드 갱신 | 해결: [invariant_conditions](hotfix/completed/2026-12-28-invariant-conditions.md) |
| CON-3 | `ensures`와 `old` | 이른 반환, `?` 전파, 여러 `old` | 통과 |
| CON-4 | 계약식의 종류 | 메서드, 옵션, 문자열, 실수 비교 | 해결: [contract_list_index](hotfix/completed/2026-12-28-contract-list-index.md), [contract_bitwise](hotfix/completed/2026-12-28-contract-bitwise.md), [contract_coalesce](hotfix/completed/2026-12-28-contract-coalesce.md) |
| CON-5 | 트레이트 메서드의 계약 | 트레이트 선언의 `requires`가 구현에 적용되는지 | 해결: [trait_method_contract](hotfix/completed/2026-12-28-trait-method-contract.md) |

계약식의 함수·메서드 호출은 컴파일러 저장소의 별도 계획(`2026-12-26-contract-clause-calls.md`, 완료)에서 다루었으므로 결함으로 세지 않았다.

## 11. 제네릭·트레이트·클로저 (GEN)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| GEN-1 | 특수화 | 폭이 좁은 타입, 실수, 튜플, 함수 값 | 통과 |
| GEN-2 | 트레이트 구현 검사 | 누락, 초과, 중복, 시그니처 불일치 | 해결: 누락·초과·타입 불일치는 통과. `mut` 불일치와 블록을 나눈 중복은 IMP-1 |
| GEN-3 | 재귀 제네릭 | 다형 재귀로 특수화가 끝나지 않는 함수 | 해결: [polymorphic_recursion](hotfix/completed/2026-12-28-polymorphic-recursion.md) |
| GEN-4 | 함수 값과 배타 규칙 | 간접 호출의 `mut` 인자 | 해결: IMP-4 |
| GEN-5 | 클로저 캡처 | 스냅샷, 중첩 캡처, 반환된 클로저, 제네릭 함수와 `impl` 안의 클로저 | 확인: [generic_function_closure](hotfix/2026-12-30-generic-function-closure.md), [generic_impl_closure_result](hotfix/2026-12-30-generic-impl-closure-result.md). 제네릭이 아닌 함수의 스냅샷, 중첩 캡처, 반환은 통과 |
| GEN-6 | 연관 함수 | `self` 없는 함수를 타입 이름으로 호출, 타입 매개변수를 통한 호출 | 확인: [type_parameter_associated_call](hotfix/2026-12-30-type-parameter-associated-call.md). 해결: [associated_function_call](hotfix/completed/2026-12-28-associated-function-call.md) |

## 12. 표준 라이브러리 (STD)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| STD-1 | 문자열 | 유니코드, 빈 구분자, 범위 밖 `slice` | 통과 |
| STD-2 | `Duration` 산술 | 생성, 더하기, 빼기, 곱하기, `abs`의 오버플로 | 해결: [duration_arithmetic_overflow](hotfix/completed/2026-12-28-duration-arithmetic-overflow.md), [duration_unit_overflow](hotfix/completed/2026-12-28-duration-unit-overflow.md) |
| STD-3 | `Duration` 출력 | `println(d)`와 `"{d}"` | 해결: [duration_direct_output](hotfix/completed/2026-12-28-duration-direct-output.md) |
| STD-4 | JSON | 중복·누락 필드, 범위 밖 숫자, 서로게이트 | 통과. 튜플의 좁은 정수는 IMP-8 |
| STD-5 | `Pool`과 `Id` | 세대, 다른 풀의 ID, 복사본 | 통과 |
| STD-6 | 경로·URL·MIME | 빈 경로, 상위 참조, 기본 포트 | 통과 |
| STD-7 | 파일 | 오류 접두사, `write_new`, `rename_new` | 통과(쓰기, 읽기, `write_new`). `rename_new`는 미검사 |

## 13. 비동기와 병렬 (ASY)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| ASY-1 | `await` 규칙 | 누락, 함수 밖 사용 | 통과 |
| ASY-2 | 태스크 스코프 | 형제 취소, 오류 전파, `defer`, 스코프 안의 `?` | 확인: [scope_question_mark_return](hotfix/2026-12-30-scope-question-mark-return.md). 해결: [async_block_return_type](hotfix/completed/2026-12-28-async-block-return-type.md) |
| ASY-3 | 중단점을 넘는 값 | `await` 앞뒤에서 좁은 타입, 실수, 맵 사용, `defer`의 지역 변수 | 확인: [async_defer_heap_binding](hotfix/2026-12-30-async-defer-heap-binding.md). `defer` 밖에서는 통과 |
| ASY-4 | `std.par` | 빈 리스트, 좁은 타입의 오버플로, 길이 불일치 | 통과. 커널 안의 함수 호출은 IMP-10 |

## 14. 모듈과 선언 (MOD)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| MOD-1 | 공개 범위 | 비공개 함수, 상수, 타입, 필드 접근 | 보류: 비공개 필드 접근은 RFC-0028 초안에서 다룸. 나머지는 통과 |
| MOD-2 | 이름 충돌 | 두 모듈의 같은 이름, 별칭, 지역 이름과 모듈 이름, 타입 매개변수, 제네릭 인스턴스의 이름 | 확인: [type_parameter_name_collision](hotfix/2026-12-30-type-parameter-name-collision.md), [generic_instance_name_collision](hotfix/2026-12-30-generic-instance-name-collision.md). 모듈, 별칭, 지역 이름 사이의 충돌은 통과 |
| MOD-3 | 순환 가져오기 | 서로 가져오는 모듈 | 통과: `E4002`로 거부 |
| MOD-4 | 어트리뷰트 인자 | 잘못된 `since` 형식, 중복, 대상 | 보류: `since`는 패키지 버전과 같은 형식 검사를 쓰며 `abc`도 허용함 |

## 15. 백엔드 일치와 견고성 (BAK)

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| BAK-1 | JIT와 Debug의 일치 | 의심 항목을 `run`으로 재실행 | 통과: 1차 진단에서 의심 항목의 JIT와 Debug 결과가 같음. 메모리 누수는 `avocet test`만 보고함(OWN-7, PAT-4) |
| BAK-2 | LLVM Release의 일치 | 같은 프로그램을 `--release`로 실행 | 확인: [forwarded_mut_argument_release](hotfix/2026-12-30-forwarded-mut-argument-release.md)의 작은 변형이 Release에서만 실패함. 1차 진단에서 결과가 달랐던 [duration_arithmetic_overflow](hotfix/completed/2026-12-28-duration-arithmetic-overflow.md)는 해결했고, 실행할 수 있는 1차 결함 케이스 50개는 Debug와 Release에서 모두 기대대로 동작함 |
| BAK-3 | 컴파일러의 비정상 종료 | 깊은 중첩, 큰 식, 깨진 입력 | 해결: PAR-5, GEN-3, TYP-2 |
| BAK-4 | 깊은 재귀 | 스택 소진의 진단 | 미검사 |
| BAK-5 | `check`와 `build`의 일치 | `check`를 통과한 프로그램이 빌드에서 실패 | 해결: CST-2, CON-4, TYP-2 |

`avocet run --offline`은 JIT 테스트와 네이티브 오브젝트 생성만 판정한다. 다른 백엔드에서만 나타나는 차이는 hotfix 문서에 명령과 결과를 남긴다.

## 16. 명세 대비 구현 누락 (IMP)

앞의 분야가 동작의 오류를 찾는다면, 이 분야는 명세의 문장과 표를 차례로 따라가며 약속한 기능이 있는지 확인한다. 명세에 있는 기능이 `E4017` 같은 미지원 진단으로 거부되는 경우도 결함으로 센다.

| ID | 점검 항목 | 방법 | 상태 |
| --- | --- | --- | --- |
| IMP-1 | 트레이트 구현 | 제네릭 트레이트, 내장 타입 구현, 이름이 겹치는 메서드, `mut` 불일치 | 해결: [trait_impl_mut_mismatch](hotfix/completed/2026-12-28-trait-impl-mut-mismatch.md), [generic_trait_impl](hotfix/completed/2026-12-28-generic-trait-impl.md), [builtin_type_trait_impl](hotfix/completed/2026-12-28-builtin-type-trait-impl.md), [trait_method_name_overlap](hotfix/completed/2026-12-28-trait-method-name-overlap.md), [duplicate_impl_method](hotfix/completed/2026-12-28-duplicate-impl-method.md) |
| IMP-2 | 타입 매개변수 제한 | 구조체·enum·`impl`에 적은 제한, `Display` 제한 | 해결: [type_parameter_bounds](hotfix/completed/2026-12-28-type-parameter-bounds.md), [impl_type_parameter_bound](hotfix/completed/2026-12-28-impl-type-parameter-bound.md), [display_generic_bound](hotfix/completed/2026-12-28-display-generic-bound.md) |
| IMP-3 | 명시적 타입 인자 | 함수 타입, 값 없는 variant, 잘못된 개수, 본문에서만 쓰는 타입 매개변수 | 확인: [type_parameter_used_in_body](hotfix/2026-12-30-type-parameter-used-in-body.md). 해결: [type_argument_count](hotfix/completed/2026-12-28-type-argument-count.md), [function_type_argument](hotfix/completed/2026-12-28-function-type-argument.md), [unit_variant_type_argument](hotfix/completed/2026-12-28-unit-variant-type-argument.md) |
| IMP-4 | 함수 값 | `mut` 매개변수, 표준 함수, variant 생성자, 클로저 변수 | 해결: [closure_mut_parameter](hotfix/completed/2026-12-28-closure-mut-parameter.md), [function_value_mut_parameter](hotfix/completed/2026-12-28-function-value-mut-parameter.md), [std_function_value](hotfix/completed/2026-12-28-std-function-value.md), [variant_constructor_adapter](hotfix/completed/2026-12-28-variant-constructor-adapter.md) |
| IMP-5 | `old(...)`의 위치 | 함수 본문과 `requires`에서 사용 | 해결: [old_outside_ensures](hotfix/completed/2026-12-28-old-outside-ensures.md) |
| IMP-6 | 리터럴·연산자·상수 | 명세의 예제, 복합 대입, `t.0.1`, 옵션 상수, `Ok(none)` 비교 | 해결: [u64_literal_conversion](hotfix/completed/2026-12-28-u64-literal-conversion.md), [string_compound_assignment](hotfix/completed/2026-12-28-string-compound-assignment.md), [nested_tuple_index](hotfix/completed/2026-12-28-nested-tuple-index.md), [const_optional](hotfix/completed/2026-12-28-const-optional.md), [ok_none_equality](hotfix/completed/2026-12-28-ok-none-equality.md) |
| IMP-7 | 값과 컬렉션 | `clone()`, `T?` 원소에 `T` 값 넣기, 필드를 변수에 대입 | 확인: [record_field_assignment](hotfix/2026-12-30-record-field-assignment.md). 해결: [clone_method](hotfix/completed/2026-12-28-clone-method.md), [optional_element_insertion](hotfix/completed/2026-12-28-optional-element-insertion.md) |
| IMP-8 | 표준 라이브러리 | 표에 적힌 함수의 존재, JSON이 지원하는 타입의 조합 | 해결: [json_tuple_integer_width](hotfix/completed/2026-12-28-json-tuple-integer-width.md), [std_io_print](hotfix/completed/2026-12-28-std-io-print.md) |
| IMP-9 | 태스크 스코프 | `TaskScope` 매개변수, 핸들을 담는 함수 타입, 제네릭 함수로 핸들 전달 | 확인: [task_handle_generic_function](hotfix/2026-12-30-task-handle-generic-function.md). 해결: [scope_parameter_spawn](hotfix/completed/2026-12-28-scope-parameter-spawn.md), [scope_handle_function_type](hotfix/completed/2026-12-28-scope-handle-function-type.md) |
| IMP-10 | `std.par` 커널 | 반복문이 있는 함수, 제네릭 함수 호출 | 해결: [kernel_function_body](hotfix/completed/2026-12-28-kernel-function-body.md), [kernel_generic_function](hotfix/completed/2026-12-28-kernel-generic-function.md) |
| IMP-11 | 진입점 | `main`의 매개변수와 반환 타입 | 해결: [main_signature](hotfix/completed/2026-12-28-main-signature.md) |
| IMP-12 | 테스트 격리 | 컴파일되지 않는 테스트와 정상 테스트를 함께 실행 | 해결: [test_error_isolation](hotfix/completed/2026-12-28-test-error-isolation.md) |

다음은 이상 동작을 관찰했지만 결함으로 세지 않고 보류했다.

| 관찰 | 보류한 이유 |
| --- | --- |
| 재귀 enum의 `==`를 `E4001`로 거부함 | 명세는 직접 재귀하는 비교 대상으로 레코드의 `T?` 필드만 든다 |
| `t.shape`처럼 괄호 없이 쓴 `Tensor`의 접근자가 `check`를 통과한 뒤 실패함 | `t.shape()`는 동작하며, 명세가 필드인지 메서드인지 밝히지 않는다 |
| 커널 안의 비트 연산·시프트·`clamp`, 계약식 안의 호출 | 0.1.7에서는 실패하지만 이후 소스에서 고쳐졌다 |
| `{str: u32}`, `[()]`, 레코드 리스트의 JSON 변환 | 명세가 지원 범위 밖으로 적었거나 범위를 분명히 정하지 않았다 |
| `const`에서 `if`, `min`, `abs`, 문자열 비교를 쓸 수 없음 | 명세가 상수 식의 범위를 정하지 않는다 |
| 타입을 정할 수 없는 `let x = none`이 통과함 | 쓰이지 않는 바인딩을 오류로 볼지 명세가 정하지 않는다 |

## 제외

C·Python FFI, GPU, 네트워크, WebAssembly는 외부 환경에 의존하므로 이번 진단에서 제외한다.
