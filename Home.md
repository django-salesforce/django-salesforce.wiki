## Welcome to the django-salesforce wiki!

The goal of this project is to make using [Salesforce runner](http://salesforce.com/) as easy as possible within the [Django Web Framework](http://djangoproject.com)

The high-level goals:
* Plug-and-play integration
* Usage of basic Salesforce features through its [REST API](http://www.salesforce.com/us/developer/docs/api_rest/ via the Django Database pattern.)

## Suggestions

### Field Naming Conventions
In both Django and Salesforce double underscores are significant, so to make custom fields work in Django, be sure to specify the `db_column` argument in the model field definition, i.e.
`Last_Login = models.DateTimeField(db_column='Last_Login__c',max_length=40)`