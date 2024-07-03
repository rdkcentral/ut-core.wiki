The `ut_kvp_profile.h` header is an extension of the `ut_kvp` framework, specifically designed for streamlined assertions within unit tests. It leverages the key-value pair (KVP) structure to simplify the validation of test results against expected outcomes.

## Key Features

* **Simplified Assertions:** Provides a concise syntax for common assertions (equality checks, string comparisons, etc.) using KVPs.
* **Test Case Configuration:** Enables loading of expected test results from YAML/JSON files for easy management and maintenance.
* **Error Reporting:** Integrates with the `ut_log` module to provide clear and informative error messages upon assertion failures.
* **Integration with ut-core:** ut_kvp_profile support is provided by **default** when using ut-core via the `-p` switch.

## Functions

### `ut_kvp_profile_open(char *fileName)`

* **Purpose:** Opens a YAML/JSON configuration file containing expected test results.
* **Parameters:**
    * `fileName`: The path to the configuration file.
* **Returns:** A `ut_kvp_status_t` value indicating success or failure.

### `ut_kvp_profile_close()`

* **Purpose:** Closes the currently open assertion configuration file.

### `ut_kvp_profile_getInstance()`

* **Purpose:** Returns the current `ut_kvp_instance_t` object containing the parsed KVP data.

## Assertion Macros

The header defines several macros for common assertion types:

* `UT_ASSERT_EQUAL_KVP_PROFILE_BOOL(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_PROFILE_UINT8(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_PROFILE_UINT16(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_PROFILE_UINT32(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_PROFILE_UINT64(checkValue, key)`
* `UT_ASSERT_EQUAL_KVP_PROFILE_STRING(checkValue, key)`

These macros compare a given `checkValue` against the value associated with the specified `key` in the KVP data structure. If the values don't match, an assertion failure is triggered.

## Get Field Marcos

The header defines several macros for common get types:

* `UT_KVP_PROFILE_GET_BOOL(key) ut_kvp_getBoolField(ut_kvp_profile_getInstance(), key)`
* `UT_KVP_PROFILE_GET_UINT8(key) ut_kvp_getUInt8Field(ut_kvp_profile_getInstance(), key)`
* `UT_KVP_PROFILE_GET_UINT16(key) ut_kvp_getUInt16Field(ut_kvp_profile_getInstance(), key)`
* `UT_KVP_PROFILE_GET_UINT32(key) ut_kvp_getUInt32Field(ut_kvp_profile_getInstance(), key)`
* `UT_KVP_PROFILE_GET_UINT64(key) ut_kvp_getUInt64Field(ut_kvp_profile_getInstance(), key)`
* `UT_KVP_PROFILE_GET_LIST_COUNT(key) ut_kvp_getListCount(ut_kvp_profile_getInstance(), key)`
* `UT_KVP_PROFILE_GET_STRING(key, pszReturnedString )`

These macros provide `Get` functionality, to readability of the code by hiding `ut_kvp_profile_getInstance()` usage.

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
ut_kvp_profile_open("my_test_config.yaml");
```

3. **Use Assertions:**

```c
bool result = my_function();
UT_ASSERT_EQUAL_KVP_PROFILE_BOOL(result, "test_case_1/expected_result");
```

## Integration with ut_log

The `ut_kvp_profile` module seamlessly integrates with the `ut_log` module to provide informative logging upon assertion failures. For example, the following code:

```c
UT_ASSERT_EQUAL_KVP_PROFILE_BOOL(false, "test_case_1/expected_result");
```

would result in a log message similar to:

```
Assertion failed: test_case_1/expected_result (expected: true, actual: false)
```

## Integrations with ut_main

`ut_kvp_profile_open()/ut_kvp_profile_close()` is already integrated into ut_main, and enabled by using the `-p profile_filename` switch

### Example of using in ut_main

- `hdmi_one_port_no_extendedEnums.yml` - Expectation is this file is saved with the tests

```yaml
hdmicec:
  features:
    extendedEnumsSupported: false
    dolbySupport: false
    sinkDevice: false
  ports: 1
```

- Passing a profile into the testing suite, will automatically open the profile

```c
./hdmi_cec -p hdmi_one_port_no_extendedEnums.yml
```

then in the testing code you would perform

```c
bool extendedEnumsSupported = ut_kvp_getBoolField( ut_kvp_profile_getInstance(), ""hdmicec/features/extendedEnumsSupported" ); 

if ( extendedEnumsSupported == false )
{
   /* Complete suite is disabled due to supportExtendedEnums == false */
    pSuite = UT_add_suite("test extended functions ", NULL, NULL );

    UT_add_test(pSuite, "test extended bool", test_bool);
    UT_add_test(pSuite, "test extended string", test_string);
    UT_add_test(pSuite, "test extended uint32", test_uint32);
}
...
bool sinkNotSupported = ut_kvp_getBoolField( ut_kvp_profile_getInstance(), ""hdmicec/features/sinkDevice" ); 

if ( sinkDevice == true )
{
    UT_add_test(pSuite, "sync device functions must return NOT_SUPPORTED", test_not_supported_sync);
}
```