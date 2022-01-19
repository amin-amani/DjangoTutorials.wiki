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
### to change character set to utf8 use below:

```
ALTER DATABASE isorteri_isorter CHARACTER SET utf8mb4 COLLATE utf8mb4_persian_ci;
```

[ref1](https://ubiq.co/database-blog/how-to-change-character-set-from-latin1-to-utf8-in-mysql/); [ref2](https://azaronline.com/blog/%D8%B1%D9%81%D8%B9-%D9%85%D8%B4%DA%A9%D9%84-%D9%86%D9%85%D8%A7%DB%8C%D8%B4-%D8%AD%D8%B1%D9%88%D9%81-%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-%D8%AF%D8%B1-mysql/)
## Transfer data SQLite to MYSQL
set database to sqlite in `settings.py`, then:
```
python manage.py dumpdata > db.json
```
set database to mysql in `settings.py`, then:
```
python manage.py migrate
python manage.py shell 
```
then in the shell:
```
from django.contrib.contenttypes.models import ContentType
ContentType.objects.all().delete()
```
then:
```
python manage.py loaddata db.json
```
if had problems in loading data like `Duplicate entry for key 'username'`, find that part in the `db.json` and remove it. then again run above command.
## Setup MySQL manually
> in Cpanel, the database is created with GUI.
1. Install MySQL Community server from [here](https://dev.mysql.com/downloads/installer/)

> You need VPN for installation.

> Easy and safe way is to download the `web installer` and install: `server`, `shell`, `workbench`, `router`, and `python connector`

2. In MySQL Workbench, Make a database schema with the right database name:

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/mysql-schema.jpg)

3. Create admin user, and give privileges:

```
CREATE USER 'isorteri_admin'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . * TO 'isorteri_admin'@'localhost';
FLUSH PRIVILEGES;
```

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/mysql-query.jpg)

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/mysql-user.jpg)

4. Install MySQL client for Django:
```
pip install mysqlclient
```
5. Migrate:
```
python manage.py makemigrations
python manage.py migrate
```
6. Add to path environment(Windows):
```
C:\Program Files\MySQL\MySQL Server 8.0\bin
```
## Import and Export data
backup database in `.sql` format

Import: in mysql workbench, `administation` > `data import` > `self contained file` > `start import`

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/mysql-import.jpg)

Export: `administation` > `data export` > `check database` > `self contained file` > `start export`

![](https://github.com/amin-amani/DjangoTutorials/blob/master/DOC/mysql-export.jpg)
