## create django project:
```
mkdir ~/django-test
cd ~/django-test
python3.6 -m venv webdevel
source webdevel/bin/activate
pip install django
django-admin startproject djangoproject .
python manage.py migrate
python manage.py createsuperuser
```
in windows use this command to activate:
```
webdevel\Scripts\activate.bat
```
## run as webserver
```
python manage.py runserver
```
## Access local server on other devices
by default django does not let access from other computers in a local network. for this you can run the server this way:
```
python manage.py runserver 0.0.0.0:8000
```
then access the server with your IP address, like:
```
192.168.1.132:8000
```
## create app
```
python manage.py startapp myhome
```
add application name into project/settings.py
here we add myhome
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'myhome',
]
```
in project folder/settings.py
on the top of file add:
import os
and modifiy file whit this:

```
'DIRS': [os.path.join(BASE_DIR, 'templates')],
```

```
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
	'DIRS': [os.path.join(BASE_DIR, 'templates')],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

## create template folder with html file inside:
put these lines into html file
```
    <p>
      Welcome to Coding Infinite Homepage.
    </p>
```
## create url file in app folder
```
touch urls.py
```
## add following lines
```
from django.urls import path

from .views import HomePageView

urlpatterns = [
    path('', HomePageView.as_view(), name='home'),
]
```
## in projec/urls.py add 
```
from django.contrib import admin
from django.urls import path,include


urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('myhome.urls')),

]
```
ref:
https://codinginfinite.com/login-page-django-authentication-tutorial-python/