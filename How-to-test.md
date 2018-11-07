## Skip a test

```python
import unittest
[...]
@unittest.skip("'test_74' will be skipped because ... (your message)")
def test_74(self):
    ok_(a == b)
```

## Catch and test warnings