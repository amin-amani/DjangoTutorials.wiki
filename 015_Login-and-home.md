# Basic definitions:
## HTML (home page):
```
<!DOCTYPE html>
<html>
<body>
<h1>Home</h1>
<p>this is home message:{{request.user}}</p>
<a href="http://127.0.0.1:8000/logout">Logout</a>
<ul>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ul>
<ul>
{% for data in datalist %}
    <li>
    {{data}}        
    </li>
{% endfor %}
</ul>
</body>
</html>
```
## HTML (login page):
```
    <div id="content-container" class="container p-none">
        <div class="lgn-container col-lg-8">
            <form id="login-form" method="post" 
                  {% comment %} action="{% url 'django.contrib.auth.views.login' %}"> {% endcomment %}
                {% csrf_token %}
                <table class="table">
                    <tr>
                        <td><label for="id_username">Username</label></td>
                        <td><input id="id_username" name="username" 
                                   type="text" class="form-control"></td>
                    </tr>
                    <tr>
                        <td><label for="id_password">Password</label></td>
                        <td><input id="id_password" name="password" 
                                   type="password" class="form-control"></td>
                    </tr>
                </table>
                {% if form.errors %}
                    <p class=" label label-danger">
                        Your username and password didn't match. 
                        Please try again.
                    </p>
                {% endif %}

                <input type="submit" value="Login" 
                       class="btn btn-primary pull-right" />
                <input type="hidden" name="next" value="{{ next }}" />
            </form>
        </div>
    </div>
```
## Views.py:
```
from django.http import response
from django.shortcuts import render,HttpResponse,redirect
from django.contrib.auth import logout,login,authenticate
# from .models import MeterList , Measurements
from django.core import serializers
from django.contrib.auth.models import User
from django.views.decorators.csrf import csrf_exempt
import decimal
import datetime
import pytz

@csrf_exempt
def LogoutRequest(request):
    logout(request)
    return  redirect('http://127.0.0.1:8000/')


@csrf_exempt
def LoginRequest(request):
    if request.method == 'POST': 
        user=authenticate(request,username=request.POST.get('username'),password=request.POST.get('password'))
        if user is not None:
            login(request,user)
            return  render(request,'Home.html',{})    
        else:
            return HttpResponse("Credentials are Incorrect")
    
    if request.user.is_anonymous:
        return  render(request,'Login.html',{}) 
    else:
        return  render(request,'Home.html',{})    
```
## urls.py:
```
from django.contrib import admin
from django.urls import path
from Login import views



urlpatterns = [

    path('', views.LoginRequest),
    path('logout/',  views.LogoutRequest),
    path('admin/', admin.site.urls),
]

```
## settings.py:
```

from pathlib import Path
import os

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/3.1/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'ask1t!afl_id7r6rb-ec%b2vmba&z+s=dq&%nc&c+w)-x4_b1#'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = ['*']


# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'Login',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'LoadProfile.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(BASE_DIR, 'static')],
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

WSGI_APPLICATION = 'LoadProfile.wsgi.application'


# Database
# https://docs.djangoproject.com/en/3.1/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}


# Password validation
# https://docs.djangoproject.com/en/3.1/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]


# Internationalization
# https://docs.djangoproject.com/en/3.1/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_L10N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/3.1/howto/static-files/

STATIC_URL = '/static/'

```
# Return back to first page after login/logout
## check `next` parameter in `login/logout view`:
```
    if request.GET.get('next'):
        return HttpResponseRedirect(request.GET.get('next'))
    else:
        return redirect('/')
```
## use one of these:
> adding a `next` parameter in `page view`:
### 1. redirect to login page on page request
```
    if request.user.is_anonymous:
        escapedURL = request.get_full_path()
        return redirect(f'/login/?next={escapedURL}')
```
### 2. redirect to login page on button press (should pass the page address to html)
```
    {% if user.is_authenticated %}
    <a href="/logout?next={{PageAddress}}">
       <p class="login">Hi {{request.user}}, Logout</p>
    </a>
    {% else %}
    <a href="/login?next={{PageAddress}}">
       <p class="login">Login</p>
    </a>
    {% endif %}
``` 