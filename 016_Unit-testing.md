## Configuration
create `tests` folder in the root of project

create `__init__.py` file

create `test_{somtihng}.py` file

## Simple test
```

from django.test import TestCase
from django.test import SimpleTestCase
from django.urls import reverse, resolve

class TestUrls(SimpleTestCase):
    def test_list(self):
        assert 1 == 1
```
## Structure
```
def setUp(self):
   #run befor starting other test functions
   pass

def tearDown(self):
   #runs after running all test functions
   pass

def test_mytest(self):
   response=self.client.get()
   self.asserEquals(response.status_code,200)  #respnse is ok
   self.assertTemplateUsed(response,"somehtml.html")

```
## Run test
```
python3 manage.py test
```
Increase test speed:
```
python manage.py test --parallel
```
Using `TestCase` creates mock databases. For speeding up, you can avoid destroying databases:
```
python manage.py test --keepdb --parallel
```
## Mock request
```
from django.test import SimpleTestCase, TestCase , RequestFactory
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
## Page status response
```
def test_page_alive(self):
    request = self.factory.get('/page')
    request.user = self.user
    response = myView(request)
    assert response.status_code == 200
```
## Anonymous user:
```
request.user = AnonymousUser
```
## Redirects
Check redirects from `myView` to `/newpage`:
```
from django.test import Client

response = myView(request)
response.client = Client()
self.assertRedirects(response, '/newpage', status_code=302,
                     target_status_code=200, fetch_redirect_response=True)
```
## Sessions
init session from client:
```
session = self.client.session
session.save()
```
do not use `request factory`:
```
request = self.factory.post('/', ajaxData)
```
instead use `client`:
```
request = self.client.post("/", ajaxData)
```

references:

https://github.com/TheDumbfounds

https://mailchi.mp/dea592ab3f6d/tips-for-getting-better-at-djang

https://www.dideo.ir/v/yt/28zdhLPZ1Zk/python-selenium-tutorial-django-functional

https://www.dideo.ir/v/yt/zUl-Tf-UEzw/django-testing-tutorial-testing-forms-%235

https://www.dideo.ir/v/yt/IKnp2ckuhzg/django-testing-tutorial-testing-models-%234
