Help for some Error Messages
----------------------------

Many Salesforce error messages are clear enough or well explained in [SOAP API docs](https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_concepts_core_data_objects.htm#exception_code_topic), the same messages in the *Partner WSDL* and they are useful also for REST API. Following messages on the border between Salesforce and the application can be surprising:

**Q:** `"...Error:`**`Table`**`'my_sfdc_application.SomeTable'`**`doesn't exist"`** is reported with a **dot before table name** in a different driver like "...sqlite...", "...postgres..." or "...mysql..." and the error is not a SalesforceError.

* Missed to set `DATABASE_ROUTERS = ["salesforce.router.ModelRouter"]` in your `settings.py` and therefore the "default" database is used instead of "salesforce"
* Missed to use the base class `salesforce.models.Model` instead of `django.db.models.Model` in that your model class.  
  
  
**Q:** `SalesforceError: `**`INVALID_TYPE`**  
&nbsp; &nbsp; &nbsp; &nbsp; ` ...`**`FROM`**` SomeSObject ...`  
&nbsp; &nbsp; &nbsp; &nbsp; ` sObject type 'SomeSObject' is not supported. ..."`

* Typo in the `db_table` name that doesn't equal to object's `API Name` in Salesforce (e.g. missing "__c").  
* The current user's permissions are insufficient for this sObject type. Some fields created by installed packages or by API calls can be set without permissions even for the System Administrator profile if he doesn't add permission himself.

**Q:** `SalesforceError: `**`INVALID_OPERATION_WITH_EXPIRED_PASSWORD`**  
&nbsp; &nbsp; &nbsp; &nbsp; ` The users password has expired, you must call SetPassword before attempting any other API operations`

* The message is clear - **change the password now**. If you use the Django service with a fixed user and password authentication, consider to set a separate user profile for that user with a password policy that never expires.
Setup / Administer / Manage users / Profiles,
Select the current user profile, click "Clone" (new name), to be cloned, click "Password Policies", edit "User passwords expire in" - "never expires". Assign the profile.

**Q:** `LokupError: {"error":"unknown_error","error_description":"retry your request"}` or `AuthenticationError` (in django-salesforce 0.7+)

* This is usually a [required TLS 1.1+ on Salesforce instance](http://salesforce.stackexchange.com/questions/139879): Production instances can work with TLS 1.0 until spring 2017 if configured so, but the sandboxes require TLS 1.1+. You should upgrade Python to 2.7.9+ or 3.4+ or upgrade your SSL libs.

**Q:** **Foreign languages terms** in the error message  
Some parts of error messages are translated to end user languages by SFDC if the database is configured with a dynamic authentization by end user's Oauth token. The following example message is a case that a Spanish end user doesn't have permission to create a Campaign because a checkbox "Marketing User" is not check in her user configuration.  
`SalesforceError: CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY` / ` entity type cannot be inserted: Campaña`  
Campaign = Campaña (Spanish) (This could be eventually fixed by adding some context from Django to error messages, but it will be redundant for English that is much more frequent language for a database connection user.)
