# it is home page
```
<!DOCTYPE html>
<html>
<body>
<h1>Home</h1>
<p>thi is home message:{{request.user}}</p>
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
it is login page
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

it is viwe.py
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
