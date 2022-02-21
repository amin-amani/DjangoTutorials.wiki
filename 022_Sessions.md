## Enable sessions
in `settings.py`:
```
SESSION_SAVE_EVERY_REQUEST = True
```
in views:
```
def myview(request):
   num = request.session.get('num', 0)
   ## Stuff
   num += 1
```