## Calling functions in views
in a situation that you define code inside another function and call it inside a view:
```
def bar(request):
   #something
   return ...

def foo(request): #THE  VIEW FUNCTION
   bar(request)
```
you cannot `return HttpResponse(...)` inside the `bar` function directly, because the view function should return the response itself.

the correct and clean way is like:
```
def bar(request):
   #something
   return ...

def foo(request): #THE  VIEW FUNCTION
   resp = bar(request)
   return HttpResponse(resp)
```