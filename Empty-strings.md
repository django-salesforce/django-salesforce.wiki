Empty strings
=============

* Empty string in the SFDC database fulfills the both condition `field_value = null` and `field_value = ''`

* Negated conditions like `.exclude(field=value)` or `~Q(field=value)` are complied by Django this way:
  * `~(field = value)` if the field attribute is `null=False`
  * `~(field = value AND field IS NOT NULL)` if the field attribute is `null=True`  
    (This is due to the required identity `qs.filter(condition)` plus `qs.exclude(condition)` === `qs.all()`)  
    but if we exclude empty string `''` or `None`, we get all without exluding anything.

* Fields defined as a formula are more complicated because because the formule can return value can be an arbitrary choice of `None` or `''`.

###Solution:

* Never use the condition `exclude()` of `~Q()` with the expression `field=''` or `field=None` for text fields. Use the positive condition `field__gt=''` instead. That is equivalent in normal DJango and it works in Salesforce.
