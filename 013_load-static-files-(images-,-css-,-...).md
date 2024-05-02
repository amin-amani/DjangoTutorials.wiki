### How it works
whenever you run the command `python manage.py collectstatic`, django copies your static files from `STATICFILES_DIRS` to `STATIC_ROOT` directory. 

- `STATIC_ROOT` is the place that django uses to load static files from at runtime.
- `STATICFILES_DIRS` is the place that django collects files from.

when you want to load a resource in your html (like a css or image), you need to give the address of that file relative to `STATIC_ROOT` directory.

example:
```
STATIC_ROOT = '/var/www/website/static/'
```
consider you have an image in:
```
/var/www/website/static/page/img.jpg
```
so in html, you should reference it like:
```
<img src="static/page/img.jpg">
```
### Solving not updating static files issue
in django whenever you run `collectstatic`, it does not update the modified files because they have the same name. to solve this you can use the `whitenoise` static storage backend.
```
pip install whitenoise==5.1.0
```
then add this to INSTALLED_APPS:
```
'whitenoise.runserver_nostatic'
```
and add this to MIDDLEWARE:
```
'whitenoise.middleware.WhiteNoiseMiddleware'
```
and add this to the end of settings.py:
```
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```
[reference](https://dev.to/learndjango/django-static-files-tutorial-1fg7)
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
An example HTML file (Look at `{% load static %}` and `src` of the image)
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

### A clean way to put customized addresses in HTML
In the `Views.py` define page address in a dictionary like this:
```
def homeRequest(request):
    return  render(request,'contact-us/index.html',{ 'PageName': 'contact-us'}) 
```

Then define the complete page address in the HTML file like this (note: you cannot nest {{ }} inside a {% %} tag):
```
{% load static %}
{% static "" as ROOT %}
.
.
.
<img src="{{ROOT}}{{PageName}}assets/1.png" alt="" />
```