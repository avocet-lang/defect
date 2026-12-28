# Hotfix 계획

결함 진단에서 찾은 Avocet 컴파일러 결함의 수정 계획이다. 심각도와 진단 항목은 [진단 목록](../checklist.md)을 따르고, 새 계획은 [template.md](template.md)를 복사해 만든다.

심각도 순서다. 원인 열의 “가설”은 증상만 확인했고 소스에서 원인을 확정하지 않았다는 뜻이다.

| 순서 | 심각도 | 결함 | 진단 항목 | 원인 | 케이스 |
| --- | --- | --- | --- | --- | --- |
| 1 | S1 | [다형 재귀 함수에서 컴파일이 끝나지 않고 메모리를 소진함](2026-12-28-polymorphic-recursion.md) | [`GEN-3`](../checklist.md) | 확인 | 없음(메모리 소진) |
| 2 | S1 | [불변 리스트를 변경 메서드로 바꿀 수 있음](2026-12-28-immutable-list-mutation.md) | [`OWN-3`](../checklist.md) | 가설 | [`immutable_list_mutation`](../../testset/defects/immutable_list_mutation.avo) |
| 3 | S1 | [`any`·`all`·`find`가 순회 중에 바뀐 원본을 읽음](2026-12-28-predicate-source-mutation.md) | [`OWN-4`](../checklist.md) | 확인 | [`predicate_source_mutation`](../../testset/defects/predicate_source_mutation.avo) |
| 4 | S1 | [깊게 중첩한 블록에서 컴파일러가 비정상 종료함](2026-12-28-deep-block-nesting.md) | [`PAR-5`](../checklist.md) | 가설 | [`deep_block_nesting`](../../testset/defects/deep_block_nesting.avo) |
| 5 | S1 | [`Result<T?, E>`에 `Ok(value)`를 넣으면 접근 위반이 발생함](2026-12-28-result-optional-payload.md) | [`TYP-2`](../checklist.md) | 가설 | [`result_optional_payload`](../../testset/defects/result_optional_payload.avo) |
| 6 | S1 | [`T?` 값을 `(T?)?` 자리에 넣으면 감싸지 않음](2026-12-28-nested-optional-wrapping.md) | [`TYP-2`](../checklist.md) | 확인 | [`nested_optional_wrapping`](../../testset/defects/nested_optional_wrapping.avo) |
| 7 | S2 | [트레이트 메서드의 계약을 검사하지 않음](2026-12-28-trait-method-contract.md) | [`CON-5`](../checklist.md) | 가설 | [`trait_method_contract`](../../testset/defects/trait_method_contract.avo) |
| 8 | S2 | [실수를 `i64`로 바꿀 때 범위를 검사하지 않음](2026-12-28-float-to-i64-range.md) | [`NUM-3`](../checklist.md) | 확인 | [`float_to_i64_range`](../../testset/defects/float_to_i64_range.avo) |
| 9 | S2 | [시프트가 덧셈보다 늦게 묶임](2026-12-28-shift-precedence.md) | [`PAR-1`](../checklist.md) | 확인 | [`shift_precedence`](../../testset/defects/shift_precedence.avo) |
| 10 | S2 | [`Duration`의 덧셈과 뺄셈이 넘치면 부호가 바뀜](2026-12-28-duration-arithmetic-overflow.md) | [`STD-2`](../checklist.md) | 확인 | [`duration_arithmetic_overflow`](../../testset/defects/duration_arithmetic_overflow.avo) |
| 11 | S2 | [`time.sec`와 `time.ms`가 큰 값을 잘못된 기간으로 바꿈](2026-12-28-duration-unit-overflow.md) | [`STD-2`](../checklist.md) | 확인 | [`duration_unit_overflow`](../../testset/defects/duration_unit_overflow.avo) |
| 12 | S3 | [상수의 순환 참조를 진단하지 않음](2026-12-28-const-cycle.md) | [`CST-2`](../checklist.md) | 확인 | [`const_cycle`](../../testset/defects/const_cycle.avo) |
| 13 | S3 | [패턴의 정수 리터럴 범위를 검사하지 않음](2026-12-28-pattern-literal-range.md) | [`TYP-3`](../checklist.md) | 가설 | [`pattern_literal_range`](../../testset/defects/pattern_literal_range.avo) |
| 14 | S4 | [`async` 블록의 `return`을 바깥 함수의 타입으로 검사함](2026-12-28-async-block-return-type.md) | [`ASY-2`](../checklist.md) | 가설 | [`async_block_return_type`](../../testset/defects/async_block_return_type.avo) |
| 15 | S4 | [`sorted`가 `bool`, 좁은 정수, `f32`를 지원하지 않음](2026-12-28-sorted-element-types.md) | [`COL-2`](../checklist.md) | 확인 | [`sorted_element_types`](../../testset/defects/sorted_element_types.avo) |
| 16 | S4 | [`contains`와 `index_of`가 구조적 동등성을 지원하지 않음](2026-12-28-contains-structural-equality.md) | [`COL-3`](../checklist.md) | 확인 | [`contains_structural_equality`](../../testset/defects/contains_structural_equality.avo) |
| 17 | S4 | [네이티브가 여러 종류의 불변식을 거부함](2026-12-28-invariant-conditions.md) | [`CON-2`](../checklist.md) | 확인 | [`invariant_conditions`](../../testset/defects/invariant_conditions.avo) |
| 18 | S4 | [계약식의 리스트 인덱스가 빌드에서 실패함](2026-12-28-contract-list-index.md) | [`CON-4`](../checklist.md) | 확인 | [`contract_list_index`](../../testset/defects/contract_list_index.avo) |
| 19 | S4 | [계약식의 비트 연산과 시프트가 빌드에서 실패함](2026-12-28-contract-bitwise.md) | [`CON-4`](../checklist.md) | 확인 | [`contract_bitwise`](../../testset/defects/contract_bitwise.avo) |
| 20 | S4 | [계약식의 `??`와 값 생성식이 빌드에서 실패함](2026-12-28-contract-coalesce.md) | [`CON-4`](../checklist.md) | 확인 | [`contract_coalesce`](../../testset/defects/contract_coalesce.avo) |
| 21 | S4 | [뒤에 선언한 상수를 참조하면 빌드가 실패함](2026-12-28-const-forward-reference.md) | [`CST-4`](../checklist.md) | 확인 | [`const_forward_reference`](../../testset/defects/const_forward_reference.avo) |
| 22 | S4 | [사용자 타입의 연관 함수를 호출할 수 없음](2026-12-28-associated-function-call.md) | [`GEN-6`](../checklist.md) | 가설 | [`associated_function_call`](../../testset/defects/associated_function_call.avo) |
| 23 | S4 | [타입 자리의 `T??`를 해석하지 못함](2026-12-28-double-optional-type.md) | [`LEX-4`](../checklist.md) | 확인 | [`double_optional_type`](../../testset/defects/double_optional_type.avo) |
| 24 | S4 | [네이티브가 `u64.to_str()`을 지원하지 않음](2026-12-28-u64-to-str.md) | [`NUM-6`](../checklist.md) | 가설 | [`u64_to_str`](../../testset/defects/u64_to_str.avo) |
| 25 | S4 | [맵 리터럴의 첫 키가 식이면 블록으로 읽음](2026-12-28-map-literal-first-key.md) | [`PAR-2`](../checklist.md) | 확인 | [`map_literal_first_key`](../../testset/defects/map_literal_first_key.avo) |
| 26 | S4 | [조건식 안의 호출 인자에 구조체 리터럴을 쓸 수 없음](2026-12-28-struct-literal-in-condition-call.md) | [`PAR-2`](../checklist.md) | 확인 | [`struct_literal_in_condition_call`](../../testset/defects/struct_literal_in_condition_call.avo) |
| 27 | S4 | [비교식 두 개를 제네릭 호출로 읽음](2026-12-28-comparison-parsed-as-generic-call.md) | [`PAR-4`](../checklist.md) | 확인 | [`comparison_parsed_as_generic_call`](../../testset/defects/comparison_parsed_as_generic_call.avo) |
| 28 | S4 | [`println(duration)`을 거부함](2026-12-28-duration-direct-output.md) | [`STD-3`](../checklist.md) | 가설 | [`duration_direct_output`](../../testset/defects/duration_direct_output.avo) |
| 29 | S4 | [비트 연산식의 리터럴이 기대 타입을 받지 못함](2026-12-28-bitwise-literal-expected-type.md) | [`TYP-1`](../checklist.md) | 가설 | [`bitwise_literal_expected_type`](../../testset/defects/bitwise_literal_expected_type.avo) |
| 30 | S4 | [`T?` 자리의 값에 기대 타입 `T`가 전달되지 않음](2026-12-28-optional-slot-expected-type.md) | [`TYP-2`](../checklist.md) | 가설 | [`optional_slot_expected_type`](../../testset/defects/optional_slot_expected_type.avo) |
| 31 | S4 | [`-> ()` 함수에서 `return ()`을 거부함](2026-12-28-unit-return-value.md) | [`TYP-9`](../checklist.md) | 확인 | [`unit_return_value`](../../testset/defects/unit_return_value.avo) |
