create tests folder in the root of project

create __init__.py file

craete test_{somtihng}.py file

write these in file in this case we have 

```

from django.test import TestCase
from django.test import SimpleTestCase
from django.urls import reverse, resolve


class TestUrls(SimpleTestCase):
    def test_list(self):
        assert 1 == 1
```

to run test:

```
python3 manage.py test
```