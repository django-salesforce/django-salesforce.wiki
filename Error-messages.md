Help for some Error Messages
----------------------------

**Q:** `"...Error: Table 'my_sfdc_application.SomeTable' doesn't exist"` is reported on a line in program file like "...sqlite...", "...postgres..." or "...mysql...".

**A:** You probably missed to set `DATABASE_ROUTERS = ["salesforce.router.ModelRouter"]` in your `settings.py` and therefore the "default" database is used instead of "salesforce" or you missed to use the base class `salesforce.models.Model` instead of `django.db.models.Model` in that your model class.  
  
  
**Q:** `SalesforceError: {'errorCode': 'INVALID_TYPE', 'message': "... FROM SomeSObject ...`  
  `sObject type 'SomeSObject' is not supported.`

**A:** Maybe the current user's permissions are insufficient for this sObject type.