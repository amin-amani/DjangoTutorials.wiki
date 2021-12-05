### change settings.py like this:

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'dbname',
        'USER': 'user',
        'PASSWORD': 'passs',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```
### after changing file run command:

```
python manage.py migrate
```

### to test MySQL database in commandline use below command:

```
mysql -u isorteri_admin -p

use databasename

SHOW DATABASES;

SHOW TABLES;
```