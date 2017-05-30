链表结构的相关函数声明
``` C
// 链表节点的结构体
typedef struct ListNode {
    const void *value;      // 节点值
    int refcount;
    struct ListNode *next;  // 指向下一节点的链表指针
    struct ListNode *prev;  // 指向上一节点的链表指针
} ListNode;

// 链表的初始化函数
static ListNode* list_initialize(ListNode * const node);
// 将一个链表节点添加到指定的链表中
static ListNode* list_add(ListNode * const head, ListNode *new_node);
// 分配一个链表节点结构并将它添加到指定的链表中
static ListNode* list_add_value(ListNode * const head, const void *value, const int count);
// 从链表中移除指定的节点
static ListNode* list_remove(ListNode * const node, const CleanupListValue cleanup_value, void * const cleanup_value_data);
// 从链表中移除指定的节点并释放该节点
static void list_remove_free(ListNode * const node, const CleanupListValue cleanup_value, void * const cleanup_value_data);
// 判断链表是否为空
static int list_empty(const ListNode * const head);
// 使用传入的函数equal_func()在链表中查找指定值
static int list_find(ListNode * const head, const void *value, const EqualityFunction equal_func, ListNode **output);
// 返回链表中的第一个值
static int list_first(ListNode * const head, ListNode **output);
// 释放链表中除了head节点外所有节点
static ListNode* list_free(ListNode * const head, const CleanupListValue cleanup_value, void * const cleanup_value_data);
```

Map结构的相关函数声明
``` C
// 为指定符号添加对应值
static void add_symbol_value(ListNode * const symbol_map_head, const char * const symbol_names[], const size_t number_of_symbol_names, const void* value, const int count);
// 获取指定符号对应的值
static int get_symbol_value(ListNode * const symbol_map_head, const char * const symbol_names[], const size_t number_of_symbol_names, void **output);
static void free_value(const void *value, void *cleanup_value_data);
// 移除一个值
static void free_symbol_map_value(const void *value, void *cleanup_value_data);
// 移除持续返回的值
static void remove_always_return_values(ListNode * const map_head, const size_t number_of_symbol_names);
```

测试环境创建函数setup_test()的代码实现
``` C
void setup_test(const char *test_name) {
    // 初始化存储预期Mock值链表
    list_initialize(&global_function_result_map_head);
    initialize_source_location(&global_last_mock_value_location);
    // 初始化存储预期参数值链表
    list_initialize(&global_function_parameter_map_head);
    initialize_source_location(&global_last_parameter_location);
}
```

测试环境清除函数teardown_test()的代码实现
``` C
void teardown_test(const char *test_name) {
    // 释放存储预期Mock值链表内所有节点
    list_free(&global_function_result_map_head, free_symbol_map_value,(void*)0);
    initialize_source_location(&global_last_mock_value_location);
    // 释放存储预期参数值链表内所有节点
    list_free(&global_function_parameter_map_head, free_symbol_map_value,(void*)1);
    initialize_source_location(&global_last_parameter_location);
}
```

Mock值和参数值使用检查函数
``` C
void fail_if_leftover_values(const char *test_name) {
    int error_occurred = 0;
    // 移除持续返回的Mock值
    remove_always_return_values(&global_function_result_map_head, 1);
    // 检查是否有剩余Mock函数值
    if (check_for_leftover_values(&global_function_result_map_head, "%s() has remaining non-returned values.\n", 1)) {
        error_occurred = 1;
    }
    // 移除持续检查参数事件
    remove_always_return_values(&global_function_parameter_map_head, 2);
    // 检查是否有未使用参数检查事件
    if (check_for_leftover_values(&global_function_parameter_map_head, "%s parameter still has values that haven't been checked.\n", 2)) {
        error_occurred = 1;
    }
    if (error_occurred) {
        exit_test(1);
    }
}
```

内存泄漏检查函数
``` C
static void fail_if_blocks_allocated(const ListNode * const check_point, const char * const test_name) {
    const int allocated_blocks = display_allocated_blocks(check_point); // 检查存储内存块链表内节点数量
    if (allocated_blocks) {
        free_allocated_blocks(check_point);
        print_error("ERROR: %s leaked %d block(s)\n", test_name, allocated_blocks);
        exit_test(1);
    }
}
```

单元测试执行函数run_test()的关键代码
``` C
int run_test(
    const char * const function_name,           // 测试用例名
    const UnitTestFunction Function,            // 测试用例函数
    void ** const state,                        
    const UnitTestFunctionType function_type,
    const void* const heap_check_point
) {
    const ListNode * const check_point = heap_check_point ? heap_check_point : check_point_allocated_blocks();
    void *current_state = NULL;
    int rc = 1;                                                 // 测试结果标记
    ...
    setup_test(function_name);                                  // 创建测试环境
    global_running_test = 1;                                    // 测试开始
    if (setjmp(global_run_test_env) == 0) {                     // 设置跳转点
        Function(state ? state : &current_state);               // 运行测试用例，进行测试
        fail_if_leftover_values(function_name);                 // Mock值和参数值使用检查
        fail_if_blocks_allocated(check_point, function_name);   // 内存泄漏检查
        global_running_test = 0;                                // 测试结束
        print_message("%s: Test completed successfully.\n", function_name);
        rc = 0;                                                 // 测试成功
    }
    else {
        global_running_test = 0;                                // 测试结束
        print_message("%s: Test failed.\n", function_name);
    }
    teardown_test(function_name);                               // 清除测试环境
    ...
    return rc;
}
```

异常断言宏定义
``` C
#if UNIT_TESTING
extern void mock_assert(const int result, const char* const expression, const char * const file, const int line);
#undef assert
#define assert(expression) mock_assert((int)(expression), #expression, __FILE__, __LINE__);
#endif // UNIT_TESTING
```

mock_assert()函数的代码实现
``` C
void mock_assert(const int result, const char* const expression, const char* const file, const int line) {
    if (!result) {
        // 判断是否预期触发
        if (global_expecting_assert) {
            longjmp(global_expect_assert_env, (int)expression);
        } else {
            print_error("ASSERT: %s\n", expression);
            _fail(file, line);
        }
    }
}
```

异常断言函数集的函数声明
``` C
// 逻辑true断言
void assert_true(const int result, const char* const expression, const char * const file, const int line);
// int值相等断言
void assert_int_equal(const int a, const int b, const char * const file, const int line);
// int值不等断言
void assert_int_not_equal(const int a, const int b, const char * const file, const int line);
// string值相等断言
void assert_string_equal(const char * const a, const char * const b, const char * const file, const int line);
// string值不等断言
void assert_string_not_equal(const char * const a, const char * const b, const char *file, const int line);
// 内存块值相等断言
void assert_memory_equal(const void * const a, const void * const b, const size_t size, const char* const file, const int line);
// 内存块值不等断言
void assert_memory_not_equal(const void * const a, const void * const b, const size_t size, const char* const file, const int line);
// int值在值区间内
void assert_in_range(const int value, const int minimum, const int maximum, const char* const file, const int line);
// int值不在值区间内
void assert_not_in_range(const int value, const int minimum, const int maximum, const char* const file, const int line);
// int值在值集合内
void assert_in_set(const void * const value, const void *values[], const size_t number_of_values, const char* const file, const int line);
// int值不在值集合内
void assert_not_in_set(const void * const value, const void *values[], const size_t number_of_values, const char* const file, const int line);
```