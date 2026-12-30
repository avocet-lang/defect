# Hotfix 계획

결함 진단에서 찾은 Avocet 컴파일러 결함의 수정 계획이다. 심각도와 진단 항목은 [진단 목록](../checklist.md)을 따르고, 새 계획은 [template.md](template.md)를 복사해 만든다.

계획을 완료하면 문서를 [`completed/`](completed/)로 옮기고 [완료 목록](completed/README.md)에 추가한다.

## 진행 중인 계획

24건이며 2026-12-30에 Linux x86-64에서 확인했다. 먼저 등록한 62건은 모두 [완료](completed/README.md)됐다.

심각도 순서다. 원인 열의 “가설”은 증상만 확인했고 소스에서 원인을 확정하지 않았다는 뜻이다.

진단 항목이 `IMP`로 시작하는 계획은 명세에 있지만 구현이 없거나 부족한 기능이다.

| 순서 | 심각도 | 결함 | 진단 항목 | 원인 | 케이스 |
| --- | --- | --- | --- | --- | --- |
| 1 | S1 | [리스트 리터럴에 `reversed()`나 `slice()`를 쓰면 해제된 원소를 읽음](2026-12-30-list-literal-reversed-release.md) | [`OWN-7`](../checklist.md) | 가설 | [`list_literal_reversed_release`](../../testset/defects/list_literal_reversed_release.avo) |
| 2 | S1 | [`mut` 매개변수에 대입한 리스트가 먼저 해제됨](2026-12-30-forwarded-mut-argument-release.md) | [`OWN-7`](../checklist.md) | 가설 | [`forwarded_mut_argument_release`](../../testset/defects/forwarded_mut_argument_release.avo) |
| 3 | S1 | [`process.run`의 입력에 `[u8]` 값을 넘기면 비정상 종료함](2026-12-30-process-run-input-literal.md) | [`TYP-2`](../checklist.md) | 확인 | [`process_run_input_literal`](../../testset/defects/process_run_input_literal.avo) |
| 4 | S1 | [`task.scope` 클로저의 `?`가 맞지 않는 반환 타입을 통과시킴](2026-12-30-scope-question-mark-return.md) | [`ASY-2`](../checklist.md) | 가설 | [`scope_question_mark_return`](../../testset/defects/scope_question_mark_return.avo) |
| 5 | S1 | [반복문에서 레코드를 자신의 필드로 다시 만들면 메모리가 누수됨](2026-12-30-record-rebuild-release.md) | [`OWN-7`](../checklist.md) | 가설 | [`record_rebuild_release`](../../testset/defects/record_rebuild_release.avo) |
| 6 | S1 | [`fold`를 `none`으로 시작하면 중간 상태가 누수됨](2026-12-30-fold-none-initial-release.md) | [`OWN-7`](../checklist.md) | 확인 | [`fold_none_initial_release`](../../testset/defects/fold_none_initial_release.avo) |
| 7 | S1 | [`defer` 안에서 `return`하면 원래 반환값이 누수됨](2026-12-30-defer-return-release.md) | [`PAT-4`](../checklist.md) | 가설 | [`defer_return_release`](../../testset/defects/defer_return_release.avo) |
| 8 | S2 | [`pop`과 `remove`가 같은 리스트를 가진 다른 변수까지 바꿈](2026-12-30-list-pop-copy-on-write.md) | [`OWN-1`](../checklist.md) | 확인 | [`list_pop_copy_on_write`](../../testset/defects/list_pop_copy_on_write.avo) |
| 9 | S2 | [리스트의 `min`과 `max`가 `NaN`을 전파하지 않음](2026-12-30-list-min-max-nan.md) | [`NUM-5`](../checklist.md) | 확인 | [`list_min_max_nan`](../../testset/defects/list_min_max_nan.avo) |
| 10 | S3 | [필드에 정의하지 않은 타입을 써도 통과함](2026-12-30-undefined-field-type.md) | [`TYP-10`](../checklist.md) | 확인 | [`undefined_field_type`](../../testset/defects/undefined_field_type.avo) |
| 11 | S3 | [제네릭 함수로 `TaskHandle`을 반환해도 통과함](2026-12-30-task-handle-generic-function.md) | [`IMP-9`](../checklist.md) | 확인 | [`task_handle_generic_function`](../../testset/defects/task_handle_generic_function.avo) |
| 12 | S4 | [레코드 필드를 변수에 다시 대입할 수 없음](2026-12-30-record-field-assignment.md) | [`IMP-7`](../checklist.md) | 가설 | [`record_field_assignment`](../../testset/defects/record_field_assignment.avo) |
| 13 | S4 | [맵 항목에 좁은 정수의 옵션 값을 대입할 수 없음](2026-12-30-map-optional-entry-assignment.md) | [`COL-4`](../checklist.md) | 가설 | [`map_optional_entry_assignment`](../../testset/defects/map_optional_entry_assignment.avo) |
| 14 | S4 | [제네릭 레코드를 값으로 갖는 맵을 비교할 수 없음](2026-12-30-map-generic-record-equality.md) | [`COL-3`](../checklist.md) | 가설 | [`map_generic_record_equality`](../../testset/defects/map_generic_record_equality.avo) |
| 15 | S4 | [표준 라이브러리의 레코드를 `==`로 비교할 수 없음](2026-12-30-std-record-equality.md) | [`COL-3`](../checklist.md) | 확인 | [`std_record_equality`](../../testset/defects/std_record_equality.avo) |
| 16 | S4 | [제네릭 함수 안에서 클로저를 쓸 수 없음](2026-12-30-generic-function-closure.md) | [`GEN-5`](../checklist.md) | 확인 | [`generic_function_closure`](../../testset/defects/generic_function_closure.avo) |
| 17 | S4 | [제네릭 `impl`의 메서드에서 `T`를 반환하는 클로저를 만들 수 없음](2026-12-30-generic-impl-closure-result.md) | [`GEN-5`](../checklist.md) | 확인 | [`generic_impl_closure_result`](../../testset/defects/generic_impl_closure_result.avo) |
| 18 | S4 | [본문에서만 쓰는 타입 매개변수에 타입 인자가 전달되지 않음](2026-12-30-type-parameter-used-in-body.md) | [`IMP-3`](../checklist.md) | 확인 | [`type_parameter_used_in_body`](../../testset/defects/type_parameter_used_in_body.avo) |
| 19 | S4 | [타입 매개변수와 인자의 타입 이름이 같으면 추론에 실패함](2026-12-30-type-parameter-name-collision.md) | [`MOD-2`](../checklist.md) | 확인 | [`type_parameter_name_collision`](../../testset/defects/type_parameter_name_collision.avo) |
| 20 | S4 | [제네릭 인스턴스와 이름이 같은 함수가 충돌함](2026-12-30-generic-instance-name-collision.md) | [`MOD-2`](../checklist.md) | 확인 | [`generic_instance_name_collision`](../../testset/defects/generic_instance_name_collision.avo) |
| 21 | S4 | [타입이 열린 변수를 대입보다 먼저 읽으면 타입을 정하지 못함](2026-12-30-open-binding-read-before-assignment.md) | [`TYP-6`](../checklist.md) | 가설 | [`open_binding_read_before_assignment`](../../testset/defects/open_binding_read_before_assignment.avo) |
| 22 | S4 | [`if` 분기 안의 클로저가 기대 타입을 받지 못함](2026-12-30-if-branch-closure-result.md) | [`TYP-1`](../checklist.md) | 가설 | [`if_branch_closure_result`](../../testset/defects/if_branch_closure_result.avo) |
| 23 | S4 | [`async` 함수의 `defer`에서 힙 값을 변수로 받을 수 없음](2026-12-30-async-defer-heap-binding.md) | [`ASY-3`](../checklist.md) | 가설 | [`async_defer_heap_binding`](../../testset/defects/async_defer_heap_binding.avo) |
| 24 | S5 | [타입 매개변수를 통한 연관 함수 호출의 진단이 잘못됨](2026-12-30-type-parameter-associated-call.md) | [`GEN-6`](../checklist.md) | 확인 | [`type_parameter_associated_call`](../../testset/defects/type_parameter_associated_call.avo) |
