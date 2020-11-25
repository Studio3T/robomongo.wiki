This document is being updated...

---------------

// Windows, release mode:  
```
\robo\bin>run_tests

*******************  Running unit tests for Release mode *******************
** Note: Only Release mode is supported on Windows

"Running file: \build\Release\src\robomongo-unit-tests\Release\robo_unit_tests.exe"
[==========] Running 3 tests from 3 test cases.
[----------] Global test environment set-up.
[----------] 1 test from RoboCrypt_CoreTests
[ RUN      ] RoboCrypt_CoreTests.encrypt_decrypt
[       OK ] RoboCrypt_CoreTests.encrypt_decrypt (70 ms)
[----------] 1 test from RoboCrypt_CoreTests (71 ms total)

[----------] 1 test from StringOperationsTests
[ RUN      ] StringOperationsTests.captilizeFirstChar
[       OK ] StringOperationsTests.captilizeFirstChar (0 ms)
[----------] 1 test from StringOperationsTests (1 ms total)

[----------] 1 test from hex_utils_tests
[ RUN      ] hex_utils_tests.test_1
[       OK ] hex_utils_tests.test_1 (0 ms)
[----------] 1 test from hex_utils_tests (0 ms total)

[----------] Global test environment tear-down
[==========] 3 tests from 3 test cases ran. (76 ms total)
[  PASSED  ] 3 tests.
```