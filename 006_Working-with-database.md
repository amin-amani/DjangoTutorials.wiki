### SYNC database and create tables
```
python manage.py makemigrations [app name]
python manage.py migrate [app name]

```

### simple add data to the database and select query
```
    MeterList.objects.get_or_create(MeterName="meter",MeterID="1234")

    selectedList = MeterList.objects.raw("select * from  dataInterface_MeterList")[0]
```