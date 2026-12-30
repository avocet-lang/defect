# 완료된 Hotfix

[진행 중인 계획](../README.md) · 완료한 결함 수정 계획과 검증 결과다.

2026-12-30에 컴파일러 저장소의 완료 기록과 대조하고 재현 코드를 다시 실행해 확인했다.

심각도 순서다. 원인 열은 등록할 때의 판단이며, “가설”은 증상만 확인했고 소스에서 원인을 확정하지 않았다는 뜻이다. 확정한 원인은 각 계획의 결과에 있다.

진단 항목이 `IMP`로 시작하는 계획은 명세에 있지만 구현이 없거나 부족한 기능이다.

| 순서 | 심각도 | 결함 | 진단 항목 | 원인 | 케이스 | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | S1 | [다형 재귀 함수에서 컴파일이 끝나지 않고 메모리를 소진함](2026-12-28-polymorphic-recursion.md) | [`GEN-3`](../../checklist.md) | 확인 | 없음(메모리 소진) | 완료 |
| 2 | S1 | [불변 리스트를 변경 메서드로 바꿀 수 있음](2026-12-28-immutable-list-mutation.md) | [`OWN-3`](../../checklist.md) | 가설 | [`immutable_list_mutation`](../../../testset/defects/immutable_list_mutation.avo) | 완료 |
| 3 | S1 | [`any`·`all`·`find`가 순회 중에 바뀐 원본을 읽음](2026-12-28-predicate-source-mutation.md) | [`OWN-4`](../../checklist.md) | 확인 | [`predicate_source_mutation`](../../../testset/defects/predicate_source_mutation.avo) | 완료 |
| 4 | S1 | [깊게 중첩한 블록에서 컴파일러가 비정상 종료함](2026-12-28-deep-block-nesting.md) | [`PAR-5`](../../checklist.md) | 가설 | [`deep_block_nesting`](../../../testset/defects/deep_block_nesting.avo) | 완료 |
| 5 | S1 | [`Result<T?, E>`에 `Ok(value)`를 넣으면 접근 위반이 발생함](2026-12-28-result-optional-payload.md) | [`TYP-2`](../../checklist.md) | 가설 | [`result_optional_payload`](../../../testset/defects/result_optional_payload.avo) | 완료 |
| 6 | S1 | [`T?` 값을 `(T?)?` 자리에 넣으면 감싸지 않음](2026-12-28-nested-optional-wrapping.md) | [`TYP-2`](../../checklist.md) | 확인 | [`nested_optional_wrapping`](../../../testset/defects/nested_optional_wrapping.avo) | 완료 |
| 7 | S1 | [트레이트 구현이 매개변수에 `mut`를 붙여도 통과하고 접근 위반이 발생함](2026-12-28-trait-impl-mut-mismatch.md) | [`IMP-1`](../../checklist.md) | 확인 | [`trait_impl_mut_mismatch`](../../../testset/defects/trait_impl_mut_mismatch.avo) | 완료 |
| 8 | S1 | [좁은 정수가 든 튜플의 JSON 변환이 할당 밖의 메모리를 읽음](2026-12-28-json-tuple-integer-width.md) | [`IMP-8`](../../checklist.md) | 확인 | [`json_tuple_integer_width`](../../../testset/defects/json_tuple_integer_width.avo) | 완료 |
| 9 | S2 | [트레이트 메서드의 계약을 검사하지 않음](2026-12-28-trait-method-contract.md) | [`CON-5`](../../checklist.md) | 가설 | [`trait_method_contract`](../../../testset/defects/trait_method_contract.avo) | 완료 |
| 10 | S2 | [실수를 `i64`로 바꿀 때 범위를 검사하지 않음](2026-12-28-float-to-i64-range.md) | [`NUM-3`](../../checklist.md) | 확인 | [`float_to_i64_range`](../../../testset/defects/float_to_i64_range.avo) | 완료 |
| 11 | S2 | [시프트가 덧셈보다 늦게 묶임](2026-12-28-shift-precedence.md) | [`PAR-1`](../../checklist.md) | 확인(명세의 오류) | [`shift_precedence`](../../../testset/defects/shift_precedence.avo) | 완료 |
| 12 | S2 | [`Duration`의 덧셈과 뺄셈이 넘치면 부호가 바뀜](2026-12-28-duration-arithmetic-overflow.md) | [`STD-2`](../../checklist.md) | 확인 | [`duration_arithmetic_overflow`](../../../testset/defects/duration_arithmetic_overflow.avo) | 완료 |
| 13 | S2 | [`time.sec`와 `time.ms`가 큰 값을 잘못된 기간으로 바꿈](2026-12-28-duration-unit-overflow.md) | [`STD-2`](../../checklist.md) | 확인 | [`duration_unit_overflow`](../../../testset/defects/duration_unit_overflow.avo) | 완료 |
| 14 | S2 | [클로저의 `mut` 매개변수가 호출한 쪽의 변수를 바꾸지 않음](2026-12-28-closure-mut-parameter.md) | [`IMP-4`](../../checklist.md) | 가설 | [`closure_mut_parameter`](../../../testset/defects/closure_mut_parameter.avo) | 완료 |
| 15 | S2 | [`ensures` 밖의 `old(...)`를 받아들여 잘못된 값을 냄](2026-12-28-old-outside-ensures.md) | [`IMP-5`](../../checklist.md) | 확인 | [`old_outside_ensures`](../../../testset/defects/old_outside_ensures.avo) | 완료 |
| 16 | S3 | [상수의 순환 참조를 진단하지 않음](2026-12-28-const-cycle.md) | [`CST-2`](../../checklist.md) | 확인 | [`const_cycle`](../../../testset/defects/const_cycle.avo) | 완료 |
| 17 | S3 | [패턴의 정수 리터럴 범위를 검사하지 않음](2026-12-28-pattern-literal-range.md) | [`TYP-3`](../../checklist.md) | 가설 | [`pattern_literal_range`](../../../testset/defects/pattern_literal_range.avo) | 완료 |
| 18 | S3 | [구조체와 enum의 타입 매개변수 제한을 검사하지 않음](2026-12-28-type-parameter-bounds.md) | [`IMP-2`](../../checklist.md) | 확인 | [`type_parameter_bounds`](../../../testset/defects/type_parameter_bounds.avo) | 완료 |
| 19 | S3 | [`main`의 매개변수와 반환 타입을 검사하지 않음](2026-12-28-main-signature.md) | [`IMP-11`](../../checklist.md) | 확인 | [`main_signature`](../../../testset/defects/main_signature.avo) | 완료 |
| 20 | S4 | [`async` 블록의 `return`을 바깥 함수의 타입으로 검사함](2026-12-28-async-block-return-type.md) | [`ASY-2`](../../checklist.md) | 가설 | [`async_block_return_type`](../../../testset/defects/async_block_return_type.avo) | 완료 |
| 21 | S4 | [`sorted`가 `bool`, 좁은 정수, `f32`를 지원하지 않음](2026-12-28-sorted-element-types.md) | [`COL-2`](../../checklist.md) | 확인 | [`sorted_element_types`](../../../testset/defects/sorted_element_types.avo) | 완료 |
| 22 | S4 | [`contains`와 `index_of`가 구조적 동등성을 지원하지 않음](2026-12-28-contains-structural-equality.md) | [`COL-3`](../../checklist.md) | 확인 | [`contains_structural_equality`](../../../testset/defects/contains_structural_equality.avo) | 완료 |
| 23 | S4 | [네이티브가 여러 종류의 불변식을 거부함](2026-12-28-invariant-conditions.md) | [`CON-2`](../../checklist.md) | 확인 | [`invariant_conditions`](../../../testset/defects/invariant_conditions.avo) | 완료 |
| 24 | S4 | [계약식의 리스트 인덱스가 빌드에서 실패함](2026-12-28-contract-list-index.md) | [`CON-4`](../../checklist.md) | 확인 | [`contract_list_index`](../../../testset/defects/contract_list_index.avo) | 완료 |
| 25 | S4 | [계약식의 비트 연산과 시프트가 빌드에서 실패함](2026-12-28-contract-bitwise.md) | [`CON-4`](../../checklist.md) | 확인 | [`contract_bitwise`](../../../testset/defects/contract_bitwise.avo) | 완료 |
| 26 | S4 | [계약식의 `??`와 값 생성식이 빌드에서 실패함](2026-12-28-contract-coalesce.md) | [`CON-4`](../../checklist.md) | 확인 | [`contract_coalesce`](../../../testset/defects/contract_coalesce.avo) | 완료 |
| 27 | S4 | [뒤에 선언한 상수를 참조하면 빌드가 실패함](2026-12-28-const-forward-reference.md) | [`CST-4`](../../checklist.md) | 확인 | [`const_forward_reference`](../../../testset/defects/const_forward_reference.avo) | 완료 |
| 28 | S4 | [사용자 타입의 연관 함수를 호출할 수 없음](2026-12-28-associated-function-call.md) | [`GEN-6`](../../checklist.md) | 가설 | [`associated_function_call`](../../../testset/defects/associated_function_call.avo) | 완료 |
| 29 | S4 | [타입 자리의 `T??`를 해석하지 못함](2026-12-28-double-optional-type.md) | [`LEX-4`](../../checklist.md) | 확인 | [`double_optional_type`](../../../testset/defects/double_optional_type.avo) | 완료 |
| 30 | S4 | [네이티브가 `u64.to_str()`을 지원하지 않음](2026-12-28-u64-to-str.md) | [`NUM-6`](../../checklist.md) | 가설 | [`u64_to_str`](../../../testset/defects/u64_to_str.avo) | 완료 |
| 31 | S4 | [맵 리터럴의 첫 키가 식이면 블록으로 읽음](2026-12-28-map-literal-first-key.md) | [`PAR-2`](../../checklist.md) | 확인 | [`map_literal_first_key`](../../../testset/defects/map_literal_first_key.avo) | 완료 |
| 32 | S4 | [조건식 안의 호출 인자에 구조체 리터럴을 쓸 수 없음](2026-12-28-struct-literal-in-condition-call.md) | [`PAR-2`](../../checklist.md) | 확인 | [`struct_literal_in_condition_call`](../../../testset/defects/struct_literal_in_condition_call.avo) | 완료 |
| 33 | S4 | [비교식 두 개를 제네릭 호출로 읽음](2026-12-28-comparison-parsed-as-generic-call.md) | [`PAR-4`](../../checklist.md) | 확인 | [`comparison_parsed_as_generic_call`](../../../testset/defects/comparison_parsed_as_generic_call.avo) | 완료 |
| 34 | S4 | [`println(duration)`을 거부함](2026-12-28-duration-direct-output.md) | [`STD-3`](../../checklist.md) | 가설 | [`duration_direct_output`](../../../testset/defects/duration_direct_output.avo) | 완료 |
| 35 | S4 | [비트 연산식의 리터럴이 기대 타입을 받지 못함](2026-12-28-bitwise-literal-expected-type.md) | [`TYP-1`](../../checklist.md) | 가설 | [`bitwise_literal_expected_type`](../../../testset/defects/bitwise_literal_expected_type.avo) | 완료 |
| 36 | S4 | [`T?` 자리의 값에 기대 타입 `T`가 전달되지 않음](2026-12-28-optional-slot-expected-type.md) | [`TYP-2`](../../checklist.md) | 가설 | [`optional_slot_expected_type`](../../../testset/defects/optional_slot_expected_type.avo) | 완료 |
| 37 | S4 | [`-> ()` 함수에서 `return ()`을 거부함](2026-12-28-unit-return-value.md) | [`TYP-9`](../../checklist.md) | 확인 | [`unit_return_value`](../../../testset/defects/unit_return_value.avo) | 완료 |
| 38 | S4 | [타입 매개변수가 있는 트레이트를 구현할 수 없음](2026-12-28-generic-trait-impl.md) | [`IMP-1`](../../checklist.md) | 확인 | [`generic_trait_impl`](../../../testset/defects/generic_trait_impl.avo) | 완료 |
| 39 | S4 | [내장 타입에 구현한 트레이트의 메서드를 호출할 수 없음](2026-12-28-builtin-type-trait-impl.md) | [`IMP-1`](../../checklist.md) | 가설 | [`builtin_type_trait_impl`](../../../testset/defects/builtin_type_trait_impl.avo) | 완료 |
| 40 | S4 | [두 트레이트의 메서드 이름이 같으면 제한을 통한 호출도 컴파일하지 못함](2026-12-28-trait-method-name-overlap.md) | [`IMP-1`](../../checklist.md) | 가설 | [`trait_method_name_overlap`](../../../testset/defects/trait_method_name_overlap.avo) | 완료 |
| 41 | S4 | [`impl<T: Trait>`의 제한을 메서드 본문에서 쓸 수 없음](2026-12-28-impl-type-parameter-bound.md) | [`IMP-2`](../../checklist.md) | 확인 | [`impl_type_parameter_bound`](../../../testset/defects/impl_type_parameter_bound.avo) | 완료 |
| 42 | S4 | [`T: Display` 값을 보간하거나 출력할 수 없음](2026-12-28-display-generic-bound.md) | [`IMP-2`](../../checklist.md) | 확인 | [`display_generic_bound`](../../../testset/defects/display_generic_bound.avo) | 완료 |
| 43 | S4 | [식 안의 타입 인자에 함수 타입을 쓸 수 없음](2026-12-28-function-type-argument.md) | [`IMP-3`](../../checklist.md) | 확인 | [`function_type_argument`](../../../testset/defects/function_type_argument.avo) | 완료 |
| 44 | S4 | [값이 없는 variant에 타입 인자를 적을 수 없음](2026-12-28-unit-variant-type-argument.md) | [`IMP-3`](../../checklist.md) | 확인 | [`unit_variant_type_argument`](../../../testset/defects/unit_variant_type_argument.avo) | 완료 |
| 45 | S4 | [`mut` 매개변수가 있는 함수를 값으로 쓸 수 없음](2026-12-28-function-value-mut-parameter.md) | [`IMP-4`](../../checklist.md) | 확인 | [`function_value_mut_parameter`](../../../testset/defects/function_value_mut_parameter.avo) | 완료 |
| 46 | S4 | [표준 라이브러리 함수를 값으로 쓸 수 없음](2026-12-28-std-function-value.md) | [`IMP-4`](../../checklist.md) | 가설 | [`std_function_value`](../../../testset/defects/std_function_value.avo) | 완료 |
| 47 | S4 | [컬렉션 메서드에 variant 생성자와 클로저 변수를 넘길 수 없음](2026-12-28-variant-constructor-adapter.md) | [`IMP-4`](../../checklist.md) | 확인 | [`variant_constructor_adapter`](../../../testset/defects/variant_constructor_adapter.avo) | 완료 |
| 48 | S4 | [변환 함수에 `i64` 범위를 넘는 리터럴을 쓸 수 없음](2026-12-28-u64-literal-conversion.md) | [`IMP-6`](../../checklist.md) | 가설 | [`u64_literal_conversion`](../../../testset/defects/u64_literal_conversion.avo) | 완료 |
| 49 | S4 | [문자열과 `Duration`에 `+=`를 쓸 수 없음](2026-12-28-string-compound-assignment.md) | [`IMP-6`](../../checklist.md) | 확인 | [`string_compound_assignment`](../../../testset/defects/string_compound_assignment.avo) | 완료 |
| 50 | S4 | [중첩 튜플의 원소를 `t.0.1`로 읽을 수 없음](2026-12-28-nested-tuple-index.md) | [`IMP-6`](../../checklist.md) | 확인 | [`nested_tuple_index`](../../../testset/defects/nested_tuple_index.avo) | 완료 |
| 51 | S4 | [옵션 타입 상수를 만들 수 없음](2026-12-28-const-optional.md) | [`IMP-6`](../../checklist.md) | 확인 | [`const_optional`](../../../testset/defects/const_optional.avo) | 완료 |
| 52 | S4 | [`Ok(none) == Ok(none)`을 컴파일하지 못함](2026-12-28-ok-none-equality.md) | [`IMP-6`](../../checklist.md) | 가설 | [`ok_none_equality`](../../../testset/defects/ok_none_equality.avo) | 완료 |
| 53 | S4 | [`clone()`을 쓸 수 없음](2026-12-28-clone-method.md) | [`IMP-7`](../../checklist.md) | 확인 | [`clone_method`](../../../testset/defects/clone_method.avo) | 완료 |
| 54 | S4 | [`[T?]`와 `Pool<T?>`에 `T` 값을 넣을 수 없음](2026-12-28-optional-element-insertion.md) | [`IMP-7`](../../checklist.md) | 가설 | [`optional_element_insertion`](../../../testset/defects/optional_element_insertion.avo) | 완료 |
| 55 | S4 | [`std.io.print`와 `std.io.println`이 없음](2026-12-28-std-io-print.md) | [`IMP-8`](../../checklist.md) | 확인 | [`std_io_print`](../../../testset/defects/std_io_print.avo) | 완료 |
| 56 | S4 | [`TaskScope`를 받은 함수에서 태스크를 만들 수 없음](2026-12-28-scope-parameter-spawn.md) | [`IMP-9`](../../checklist.md) | 확인 | [`scope_parameter_spawn`](../../../testset/defects/scope_parameter_spawn.avo) | 완료 |
| 57 | S4 | [커널이 호출하는 함수에 반복문과 가변 변수를 쓸 수 없음](2026-12-28-kernel-function-body.md) | [`IMP-10`](../../checklist.md) | 확인 | [`kernel_function_body`](../../../testset/defects/kernel_function_body.avo) | 완료 |
| 58 | S4 | [커널에서 제네릭 함수를 호출하면 힙 타입으로 잘못 판단함](2026-12-28-kernel-generic-function.md) | [`IMP-10`](../../checklist.md) | 확인 | [`kernel_generic_function`](../../../testset/defects/kernel_generic_function.avo) | 완료 |
| 59 | S5 | [서로 다른 `impl` 블록의 중복 메서드를 `E4017`로 보고함](2026-12-28-duplicate-impl-method.md) | [`IMP-1`](../../checklist.md) | 확인 | [`duplicate_impl_method`](../../../testset/defects/duplicate_impl_method.avo) | 완료 |
| 60 | S5 | [타입 표기의 타입 인자 개수를 검사하지 않음](2026-12-28-type-argument-count.md) | [`IMP-3`](../../checklist.md) | 가설 | [`type_argument_count`](../../../testset/defects/type_argument_count.avo) | 완료 |
| 61 | S5 | [함수 타입 안의 `[TaskHandle<T>]`를 `E4017`로 보고함](2026-12-28-scope-handle-function-type.md) | [`IMP-9`](../../checklist.md) | 가설 | [`scope_handle_function_type`](../../../testset/defects/scope_handle_function_type.avo) | 완료 |
| 62 | S5 | [오류가 있는 테스트 하나 때문에 다른 테스트까지 실행되지 않음](2026-12-28-test-error-isolation.md) | [`IMP-12`](../../checklist.md) | 확인 | 없음(러너로 표현 불가) | 완료 |
