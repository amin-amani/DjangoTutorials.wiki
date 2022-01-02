## Requirements
```
import datetime
import jdatetime
import locale
from dateutil import tz
```
## Set Locale
```
tehran = tz.gettz("Asia/Tehran")
```
## Settings
```
LANGUAGE_CODE = "en-us"
TIME_ZONE = "Asia/Tehran"
USE_I18N = True
USE_L10N = False
USE_TZ = True
DATETIME_FORMAT = "Y-m-d H:M:S"
```
## Naive to Aware
```
def Utc2Tehran(date):
    return date+"+03:30"
```
## Make Gregorian datetime object
```
datetime = datetime.datetime(year, month, day, hour, minute, second, tzinfo = tehran)
```
or
```
datetime = datetime.datetime.fromisoformat("2021-12-23 20:14:34")
date = Utc2Tehran(date)
```
## Convert Gregorian to Jalali
The input should be a datetime object (made either with `datetime` or `jdatetime`. but `datetime` is preferred)
```
datetime = jdatetime.datetime.fromgregorian(datetime=date)
```
## Now
these are the same for `datetime` and `jdatetime`
```
DateTime = jdatetime.datetime.now()
```
> 1400-10-12 17:01:44.922324

In standard format:
```
DateTime = jdatetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```
> 1400-10-12 17:01:44