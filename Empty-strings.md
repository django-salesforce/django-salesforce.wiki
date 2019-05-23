Empty strings
=============

* **Never use a negative condition `.exclude(some_field='')`** or `.exclude(some_field=None)` for text fields or a similar condition `~Q(...)`.
**Use** an equivalent positive condition **`.filter(some_field__gt='')` instead**. That works correctly in both Django with normal databases and with django-salesforce.

### Explanation:

* Empty string in the SFDC database fulfills the condition `field_value = null` and also `field_value = ''`

* Negated conditions like `.exclude(field=value)` or `~Q(field=value)` are complied by Django to SOQL this way:
  * `NOT (field = value)` if the field is required (`CharField(null=False,...)`)
  * `NOT (field = value AND field != NULL)` if the field is not required (default `CharField(null=True,...)`)   
    but if we exclude an empty string `''` or `None`, we get .all() without excluding anything.

* Fields defined as a formula are more complicated because the formula can return a value that can be an arbitrary `None` or `''`.