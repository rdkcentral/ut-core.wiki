The `ut_kvp_assert.h` header is an extension of the `ut_kvp` framework, specifically designed for streamlined assertions within unit tests. It leverages the key-value pair (KVP) structure to simplify the validation of test results against expected outcomes.

## Key Features

* **Simplified Assertions:** Provides a concise syntax for common assertions (equality checks, string comparisons, etc.) using KVPs.
* **Test Case Configuration:** Enables loading of expected test results from YAML/JSON files for easy management and maintenance.
* **Error Reporting:** Integrates with the `ut_log` module to provide clear and informative error messages upon assertion failures.

## Functions

### `ut_kvp_assert_open(char *fileName)`

* **Purpose:** Opens a YAML/JSON configuration file containing expected test results.
* **Parameters:**
    * `fileName`: The path to the configuration file.
* **Returns:** A `ut_kvp_status_t` value indicating success or failure.

### `ut_kvp_assert_close()`

* **Purpose:** Closes the currently open assertion configuration file.

### `ut_kvp_assert_getInstance()`

* **Purpose:** Returns the current `ut_kvp_instance_t` object containing the parsed KVP data.

## Assertion Macros

The header defines several macros for common assertion types:

* `UT_ASSERT_EQUAL_KVP_BOOL(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_UINT32(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_UINT64(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_STRING(checkValue, key)` 

These macros compare a given `checkValue` against the value associated with the specified `key` in the KVP data structure. If the values don't match, an assertion failure is triggered.

## Example Usage

1. **Create a Configuration File:**

```yaml
test_case_1:
  expected_result: true
test_case_2:
  expected_result: 12345
```

2. **Open the File:**

```c
ut_kvp_assert_open("my_test_config.yaml");
```

3. **Use Assertions:**

```c
bool result = my_function();
UT_ASSERT_EQUAL_KVP_BOOL(result, "test_case_1/expected_result");
```

## Integration with ut_log

The `ut_kvp_assert` module seamlessly integrates with the `ut_log` module to provide informative logging upon assertion failures. For example, the following code:

```c
UT_ASSERT_EQUAL_KVP_BOOL(false, "test_case_1/expected_result");
```

would result in a log message similar to:

```
Assertion failed: test_case_1/expected_result (expected: true, actual: false)
```


