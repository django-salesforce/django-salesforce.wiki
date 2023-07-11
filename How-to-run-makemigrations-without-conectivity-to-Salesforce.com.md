Some people want to run `makemigrations` in CI/CD environments without connectivity to salesforce.com.

The easiest solution is to create some settings file without Salesforce.com: `my_settings_no_salesforce.py`
``` python
from my_settings_module import *

del DATABASES['salesforce']
```
then run
```
python manage.py makemigrations --settings=my_settings_no_salesforce
```

----

This can not be implemented in django-salesforce because the Django command ``makemigrations`` discovers a list of all tables in all connected databases at the beginning. It is not a bug of Django because then it asks for a list of all migrations applied in a database to prevent a deadlock in some database caused by dependency of some applied and unapplied migrations. Django-salesforce should not skip the request for the list of tables because it can not bedistinguished at the beginning if a command "makemigrations" is running or a command "inspectdb" (which really needs a list of tables).