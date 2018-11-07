## Skip a test

```python
import unittest

@unittest.skip("'test_74' will be skipped because of/until")
def test_74(self):
    ok_(a == b)
```

## Catch and test warnings