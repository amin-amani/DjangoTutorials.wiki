### Make sure that django.contrib.staticfiles is included in your INSTALLED_APPS.
first edit settings.py like this:
```
STATIC_ROOT ='/c/Users/user/DjangoProjects/LoadProfile/dataInterface/static'
STATIC_URL = '/static/'
```
### place this in html file for test:
```
  {% load static %}
  <img src="{% static 'heart2.svg' %}" alt="My image">
```
