## Test that an assertion is raised

Sometimes a test needs to verify that an exception is raised at an appropriate time. Such a test can be written with the help of the `TestCase` object, from the `unittest` library. This provides a bevy of assertion methods that provide a bit more flexibility than using an `assert` statement, and can be used as part of a context manager, such as `with`:


```python
from unittest import TestCase

# Create object for accessing unittest assertions
assertions = TestCase("__init__")


def test_create_hash():
    """Test that the expected exception is raised if the file doesn't exist."""
    test_file = "/this/is/not/a/file"

    with assertions.assertRaises(download.PyaniIndexException):
        download.create_hash(test_file)
```

The use of the assertion methods also comes with the benefit of more informative error messages when something fails. Compare:

```python
x = 5
y = 4
assert x == y

---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/tmp/ipykernel_45569/1664696404.py in <module>
      1 x = 5
      2 y = 4
----> 3 assert x == y

AssertionError: 
```

to:

```python
---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
/tmp/ipykernel_45569/4253637618.py in <module>
      1 x = 5
      2 y = 4
----> 3 assertions.assertEqual(x, y)

~/Software/miniconda3/lib/python3.8/unittest/case.py in assertEqual(self, first, second, msg)
    910         """
    911         assertion_func = self._getAssertEqualityFunc(first, second)
--> 912         assertion_func(first, second, msg=msg)
    913 
    914     def assertNotEqual(self, first, second, msg=None):

~/Software/miniconda3/lib/python3.8/unittest/case.py in _baseAssertEqual(self, first, second, msg)
    903             standardMsg = '%s != %s' % _common_shorten_repr(first, second)
    904             msg = self._formatMessage(msg, standardMsg)
--> 905             raise self.failureException(msg)
    906 
    907     def assertEqual(self, first, second, msg=None):

AssertionError: 5 != 4
```