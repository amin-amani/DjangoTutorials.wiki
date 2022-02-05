create `tests` folder in the root of project

create `__init__.py` file

create test_{somtihng}.py file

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
some assertions:

```
def setUp(self):
   #run befor starting other test functions
   self.client=Client()
def tearDown(self):
   #runs after running all test functions
   pass
def test_mytest(self):
   response=self.client.get()
   self.asserEquals(response.status_code,200)  #respnse is ok
   self.assertTemplateUsed(response,"somehtml.html")

```
## Mock request
```
from django.test import TestCase , RequestFactory
from django.test import SimpleTestCase
from Homepage.views import myFunction, myView

self.factory = RequestFactory()
self.user = User.objects.create_user(
            username='user', password='password')
```
Mock a GET request:
```
    def test_page_alive(self):
        request = self.factory.get('/page')
        request.user = self.user
        response = myView(request)
        assert response.status_code == 200
```
Mock a POST request:
```
    def test_empty_label(self):
        request = self.factory.post('/page', {'key': 'value'})
        assert myFunction(request)=="Some response"
```
references:

https://github.com/TheDumbfounds

https://mailchi.mp/dea592ab3f6d/tips-for-getting-better-at-djang

https://www.dideo.ir/v/yt/28zdhLPZ1Zk/python-selenium-tutorial-django-functional

https://www.dideo.ir/v/yt/zUl-Tf-UEzw/django-testing-tutorial-testing-forms-%235

https://www.dideo.ir/v/yt/IKnp2ckuhzg/django-testing-tutorial-testing-models-%234
