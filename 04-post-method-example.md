
### in your app in  view file add lines like this:
```
from django.shortcuts import render,HttpResponse,redirect
from django.contrib.auth import logout,login,authenticate
from .models import MeterList
from django.core import serializers
from django.contrib.auth.models import User
from django.views.decorators.csrf import csrf_exempt

# Create your views here.
@csrf_exempt #to prevent error forbidden (csrf cookie not set.) django
def Login(request):
    if request.method == 'POST':
        user=authenticate(request,username=request.POST.get('username'),password=request.POST.get('password'))
        if user is not None:
            login(request,user)
            return  HttpResponse("Logged indn ok")
        else:
            return HttpResponse("Credentials are Incorrect")
    else:
        return  HttpResponse("{% csrf_token %}")
```
