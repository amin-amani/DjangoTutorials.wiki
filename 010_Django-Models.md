## in order to create database and tables put this part in app/models.py
```
from django.db import models


class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField('date published')


class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```
## rebuild database 
```
python manage.py makemigrations {appname}
```
## now we can write into database table with python shell
```
$ python manage.py shell
Python 3.6.9 (default, Jul 17 2020, 12:50:27) 
[GCC 8.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from polls.models import  Question
>>> from django.utils import timezone
>>> q = Question(question_text="What's new?", pub_date=timezone.now())
>>> q.save()

```
## we can read database via python shell
```
$ python manage.py shell
Python 3.6.9 (default, Jul 17 2020, 12:50:27) 
[GCC 8.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from polls.models import  Question
>>> q = Question.objects.get(pk=1)
>>> q.question_text
"What's new? there!"
```
## Field Types
### Image
Install Pillow:
```
pip install Pillow
```
in models.py:
```
class ImageLabels(models.Model):
    DateTime = models.DateTimeField()
    UserName = models.CharField(max_length=40)
    Image = models.ImageField(upload_to='static/annotation-dataset/')
```