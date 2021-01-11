### create APP
```
python manage.py startapp {appname}
```
### add your app in setting.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'products',
]
```

### go tp app modles.py and edit this file
```
class Product(models.Model):
    name=models.TextField()
    desc=models.TextField()
    price=models.TextField()
```
### after use these commands to create and sync database with django
```
python manage.py makemigrations
python manage.py migrate --run-syncdb 
```
go to admin.py in your app and write these:
```
from django.contrib import admin
# Register your models here.
from .models import Products
admin.site.register(Products)
```
