### Loading Static files embedded in HTML files 

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/static_files.PNG)
 
At the end of seetings.py write these: (The `STATICFILES_DIRS` is the real address of the image file. The `STATIC_URL` is the address that appears in the user's URL and does not matter in practice.)
```
STATICFILES_DIRS = [
    BASE_DIR / "static",
    '/var/www/static/',
]
STATIC_URL = '/static/'
```
An example HTML files (Look at `{% load static %}` and `src` of the image:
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
      <img
        src="{% static '/1.png' %}"
       />
  </body>
</html>

```