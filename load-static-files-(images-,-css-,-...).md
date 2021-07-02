### Loading Static files embedded in HTML files 

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/static_files.PNG) 
at the end of seetings.py write these:
```
STATICFILES_DIRS = [
    BASE_DIR / "static",
    '/var/www/static/',
]
STATIC_URL = '/static/'
```
there is an example HTML files
```
{% load static %}
<!DOCTYPE html>
<html lang="fa" dir="rtl">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>MainPage</title>
  </head>
  <body>

      {% comment %} <img src="{% static 'my_app/example.jpg' %}" alt="My image"> {% endcomment %}
      <img

        src="{% static '/1.png' %}"
       />
  </body>
</html>

```