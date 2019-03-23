Empty strings
=============

* **Never use a negative condition `.exclude(some_field='')`** or `.exclude(some_field=None)` for text fields or a similar condition `~Q(...)`.
**Use** an equivalent positive condition **`.filter(some_field__gt='')` instead**. That works correctly in both Django with normal databases and with django-salesforce.

### Explanation:

* Empty string in the SFDC database fulfills the both condition `field_value = null` and `field_value = ''`

* Negated conditions like `.exclude(field=value)` or `~Q(field=value)` are complied by Django this way:
  * `NOT (field = value)` if the field is required (`null=False` in models)
  * `NOT (field = value AND field IS NOT NULL)` if the field is not required (`null=True` by default)  
    (This is due to the required identity `qs.filter(condition)` plus `qs.exclude(condition)` === `qs.all()`)  
    but if we exclude empty string `''` or `None`, we get all without excluding anything.

* Fields defined as a formula are more complicated because the formula can return a value that can be an arbitrary `None` or `''`.