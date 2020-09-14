### create html like this

in  project_folder/templates/polls/index.html
````
{% if latest_question_list %}
    <ul>
    {% for question in latest_question_list %}
        <li><a href="/polls/{{ question.id }}/">{{ question.question_text }}</a></li>
    {% endfor %}
    </ul>
{% else %}
    <p>No polls are available.</p>
{% endif %}	
```
### write app/viwe like this

```
from django.shortcuts import render

from django.http import HttpResponse
from django.template import loader
from .models import Question
import os

# Build paths inside the project like this: BASE_DIR / 'subdir'.
DIRNAME = os.path.abspath(os.path.dirname(__file__))

def index(request):
    latest_question_list = Question.objects.order_by('-pub_date')[:5]
    template = loader.get_template('index.html')
    context = {
        'latest_question_list': latest_question_list,
    }
    return HttpResponse(template.render(context, request))
```
### add this in setting.py
```
'DIRS': [os.path.join(BASE_DIR, 'templates/polls/')],
```