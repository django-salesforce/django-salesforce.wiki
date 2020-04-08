<style type="text/css">
h1 {color:red;}

p {color:blue;}
</style>

**The empty string `''`** and the **NULL** (None in Python) are **the same in a Salesforce database and in SOQL**, but it is very different from normal SQL in Django filters.  

Therefore **never use a negative filter .exclude() with an empty string.**, e.g never use **`Contact.objects.exclude(first_name='')`** because this is true for all rows: `FirstName != '' OR FirstName = NULL`.

It is normal that an `.exclude(field='text')` will select exactly opposite rows than `.filter(field='text')`, that all other values including a NULL value. But because the NULL and empty string are the same then would select really all without excluding anything. A filter with negative Q object **`.filter(~Q(last_name=''))`** is the same as **`.exclude(last_name='')`**.

<h4> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; all variants in the same column are the same</h3>


| positive                  | negative           |
|---------------------------|--------------------|
|`.filter(first_name='')`   | **`.filter(first_name__gt='')`** &nbsp; this is a recommended way<br/><br/> ~~`.exclude(first_name='')`~~ this is incorrect because it selects all rows  |
|`.filter(first_name=None)` | `.exclude(first_name=None)` <br><br> `.filter(first_name__isnull=False)` |

<h3>Notes:</h3>

* This can be a problem only for char fields with **`null=True`** like `fist_name = models.CharField(null=False)`.  
  Required fields with null=False are easy because they contain only non-empty values. An interesting combination is a optional field that is written as `models.CharField(default='')`

* Fields defined as a formula are different because the formula can return a null or an empty string, but not a value that is a null and an empty string at the same time.

* More info is in an issue [Excluding Empty Strings](https://github.com/django-salesforce/django-salesforce/issues/143) - An issue that results from the leaky abstraction between Salesforce and an RDBMS.