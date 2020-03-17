## Fetch test examples directly from page

Description can be fetched currently by curl, but test examples require headless browser

## Add dependencies from codewars

mostly for tests: https://github.com/Codewars/codewars.com/wiki/Language-Ruby#packages

## Missing test methods

I did not see them but they are mentioned: https://github.com/Codewars/codewars.com/wiki/Codewars-Ruby-Test-Framework

Test.assert_equals(actual, expected, msg = nil)
Checks that the actual value equals the expected value.

Test.assert_not_equals(actual, unexpected, msg = nil)
Checks that the actual value does not equal the unexpected value.

Test.expect_error(msg, &block)
Checks that block raises an error.

Test.expect_no_error(msg, &block)
Checks that block raises no error.

Test.expect(passed, msg = nil)
Checks that passed is truthy.

Utilities

Test.random_number()
Returns a random number.

Test.random_token()
Returns a random string.