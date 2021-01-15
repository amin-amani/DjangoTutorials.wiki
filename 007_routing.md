### Access server from other deives on network
set ALLOWED_HOSTS = ['*'] in settings.py
and run server like this:
```
python manage.py runserver 0.0.0.0:8000
```