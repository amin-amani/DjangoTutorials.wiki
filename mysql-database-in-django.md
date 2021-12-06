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

INSERT INTO Homepage_registerorder (name, phoneNumber,device, date ) VALUES("Learn PHP","aapc" ,"+12125552368", NOW());
```
to change character set to utf8 use below:

```
ALTER DATABASE isorteri_isorter CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

```

ref:

https://ubiq.co/database-blog/how-to-change-character-set-from-latin1-to-utf8-in-mysql/