## Create new user
```
python manage.py createsuperuser
```
you can leave inputs other than user name and password.

## Delete suepruser
```
python manage.py shell
from django.contrib.auth.models import User
User.objects.get(username="joebloggs", is_superuser=True).delete()
```