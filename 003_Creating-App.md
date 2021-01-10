### create APP
```
python manage.py startapp {appname}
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
python manage.py makemigrate
```