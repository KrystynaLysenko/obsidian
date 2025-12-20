## `assert` statement
It is used for performing simple tests(can be used on their own), it can be used to see if the condition is met. If the condition is *False* then it raises `AssertionError` with an optional error message.
```
assert <condition>, 'Message if condition is not met'
```

## `unittest` framework
This module is included in the standard library, it can be imported like so `import unittest`.
It provides us with a *test runner*, it is a component that *collects* and *executes* the tests and then *provides results* to the user. The framework also provides *test grouping*, *setup*, *teardown*, *skipping*, and other features.
The first thing we have to do is to create a class that inherits from `unittest.TestCase`. This class will serve as a collection of our *testing functions*. Every test function has to start with a word `test`.

> [!NOTE] 
> Instead of `assert` we have to use `assertEqual` method of `unittest.TestCase`. They *do NOT raise exceptions*.

We call `unittest.main()` to run tests.

**Example code**:
```
# Importing unittest framework  
import unittest  
  
# Function that gets tested  
def times_ten(number):  
    return number * 100  
  
# Test class  
class TestTimesTen(unittest.TestCase):  
    def test_multiply_ten_by_zero(self):  
        self.assertEqual(times_ten(0), 0, 'Expected times_ten(0) to return 0')  
  
    def test_multiply_ten_by_one_million(self):  
        self.assertEqual(times_ten(1000000), 10000000, 'Expected times_ten(1000000) to return 10000000')  
  
    def test_multiply_ten_by_negative_number(self):  
        self.assertEqual(times_ten(-10), -100, 'Expected add_times_ten(-10) to return -100')  
  
# Run the tests  
unittest.main()
```

# Assert Methods
There are 3 commonly used methods for testing equality and membership:
- `assertEqual`: takes **2 arguments** and checks if they are equal. If they are not, test fails.
- `assertIn`: takes **2 arguments** and checks if the first argument is found in the second one, which should be a container. If not, test fails.
- `assertTrue`: takes a **single argument**, and checks if it evaluates to `True`. If it doesn't, test fails.

The equivalent `assert` statements would be the following:

| Method                        | Equivalent               |
| ----------------------------- | ------------------------ |
| `self.assertEqual(2, 5)`      | `assert 2 == 5`          |
| `self.assertIn(5, [1, 2, 3])` | `assert 5 in [1, 2, 3]`  |
| `self.assertTrue(0)`          | `assert bool(0) is True` |

## Conditions related to numbers (**quantitative methods**)

- `assertLess`: takes 2 arguments, and checks if the first argument is *less* than a second one
- `assertAlmostEqual`: takes 2 arguments, and checks that their difference, *when rounded to 7 decimal places, is 0*. In other words, they are **almost equal**

The equivalent `assert` statements would be the following:

| Method                              | Equivalent                         |
| ----------------------------------- | ---------------------------------- |
| `self.assertLess(2, 5)`             | `assert 2 < 5`                     |
| `self.assertAlmostEqual(.22, .225)` | `assert round(.22 - .225, 7) == 0` |
The whole list **quantitative methods** can be found in *Pyhton documentation*.
## Exceptions and Warning Methods
*Warnings* are types of ==exception==.
- `assertRaises`: takes an *exception type* as the first argument, and a *function* as a second argument, and an *arbitrary number of arguments* as the rest. Checks if the function raises as exceptions. Test passes if the exception is raised. This method can be used for custom exceptions as well.
```
self.assertRaises(specificException, function, functionArguments...)
```
- `assertWarns`: takes a *warning type* as a first argument, a *function reference* as a second argument, and an *arbitrary number of arguments* for the rest. Checks that the warning occurs. Passes if warning is triggered.
```
self.assertWarns(specificWarning, function, functionArguments...)
```

# Parameterizing Tests
By parameterizing tests, we can leverage the functionality of a single test to get a large amount of coverage of different inputs. To accomplish test parameterization, the `unittest` framework provides us with the [`subTest` context manager](https://docs.python.org/3/library/unittest.html#distinguishing-test-iterations-using-subtests).
>[!NOTE] Remember
> A **context manager** is used to open and close (clear up) resources, uses `with` statement.

Example:
```
import unittest  
  
# The function we want to test  
def times_ten(number):  
    return number * 100  
  
# Our test class  
class TestTimesTen(unittest.TestCase):  
      
    # A test method  
    def test_times_ten(self):  
        for num in [0, 1000000, -10]:  
            with self.subTest():  # to add detail use "with self.subTest(num):"
                expected_result = num * 10  
                message = 'Expected times_ten(' + str(num) + ') to return ' + str(expected_result)  
                self.assertEqual(times_ten(num), expected_result, message)
```
By using `subTest`, each iteration of our loop is treated as an individual test. Python will run the code inside of the context manager on each iteration, and if one fails, it will return the failure as a **separate** test case failure.

# Test Fixtures
Tests need to occur in a *known state*. If the conditions in which test runs, are not controlled, it can lead to *false negatives* or *false positives*.
**Test Fixtures** provide us with mechanism to *set up* (putting tests into a known state) or *tear down* (restoring the state prior to tests). They make our results more *reliable*.
Example:
```
def power_cycle_device():  
  print('Power cycling bluetooth device...')  
  
class BluetoothDeviceTests(unittest.TestCase):  
  def setUp(self):  # test fixture
    power_cycle_device()  
  
  def test_feature_a(self):  
    print('Testing Feature A')  
  
  def test_feature_b(self):  
    print('Testing Feature B')  
  
  def tearDown(self):  # test fixture
    power_cycle_device()
```
- `setUp(self)` sets the state up
- `teardoewn(self)` restores everything to pre-test state
`unittest` automatically identifies them. 

>[!NOTE]
>`setUp` and `tearDown` run *every test*!

Another way we can use test fixtures is to run them *once pre test class*. For that we use the following:
- `setUpClass(cls)`
- `tearDownClass(cls)`
We are passing *class instance (cls)* as a parameter.

>[!NOTE]
> We have to use `@classmethod` decorator before them.

We can use test to set up methods to instantiate objects or gather any other data. It is a good practice to run test fixtures once per test, but if it has a large cost (takes a long time), they it might make more sense to run them once per test class.

# Skipping tests
Sometimes we want the tests to run only in particular contexts. The `unittest` provides two ways to do that:
### `@unittest` skip decorator
	- There are 2 decorators to accomplish this goal:
		1. `@unittest.skipUnless(<condition>, "message")
		2. `@unittest.skipIf(<condition>, "message")`
		3. `@unittest.skip` - without a condition
For example, this test will be *skipped if the OS is not Linux*:
```
import sys  
  
class LinuxTests(unittest.TestCase):  
  
    @unittest.skipUnless(sys.platform.startswith("linux"), "This test only runs on Linux")  
    def test_linux_feature(self):  
        print("This test should only run on Linux")  
  
    @unittest.skipIf(not sys.platform.startswith("linux"), "This test only runs on Linux")  
    def test_other_linux_feature(self):  
        print("This test should only run on Linux")
```
- The `skipUnless` option skips the test if the condition evaluates to `False`.
- The `skipIf` option skips the test if the condition evaluates to `True`.

### `skipTest()` method
The second way to skip tests is to call the `skipTest` method of the `TestCase` class, as in this example:

```
import sys  
  
class LinuxTests(unittest.TestCase):  
  
    def test_linux_feature(self):  
        if not sys.platform.startswith("linux"):  
            self.skipTest("Test only runs on Linux")
```

# Expected Failures
Sometimes we have a test that *we know will fail*. Rather than simply skipping the test, `unittest` provides a way to mark tests as expected failures. Expected failures are counted as passed in our test results. If the test *passes* when we *expected it to fail*, then it is marked as *failed* in test results.
To set up such test we have to use an `@unittest.expectedFailure` decorator, that takes *no arguments*. For example:
```
class FeatureTests(unittest.TestCase):  
  
    @unittest.expectedFailure  
    def test_broken_feature(self):  
        raise Exception("This test is going to fail")  # will always fail, cause we raise an exception
```
The test failure did not cause any failures in our test results because it was marked as expected.