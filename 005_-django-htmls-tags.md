
### assume we want to display user name in Django rendered HTML file
put these in view
```
def Home(request):
    return render(request,"Home.html",{})
```
put these into HTML template file
```
<!DOCTYPE html>
<html>
<body>
<h1>Home</h1>
<p>this is home message:{{request.user}}</p>

</body>
</html>
```
### for loop 
```
<ul>
{% for data in datalist %}
    <li>
    {{data}}        
    </li>
{% endfor %}
</ul>
```

ref:
Built-in template tags and filters