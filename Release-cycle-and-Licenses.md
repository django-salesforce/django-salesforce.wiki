The release cycle follows the minor releases of Django. Every specific Django version requires the same or higher django-salesforce minor version because almost every new Django required several non-trivial fixes in django-salesforce. So the compatibility has already been verified this way. A new django-salesforce version X.Y should be released usually shortly before the same new minor Django version X.Y. Some patch versions X.Y.Z are released before a new minor X.Y+1. Patch versions are backward compatible. They can however add new features. Some very old versions of Django or Python after their end of life could be removed in a patch version if it is expectable and really necessary.

## Supported versions

Exactly one Django version in its extended support period can be freely used with django-salesforce under MIT license.(See first at the picture of [Versions supported by Django](https://www.djangoproject.com/download/#supported-versions) at djangoproject.com. Then you will see at the following picture how these versions will be supported free or only with a licence key if you prefer MIT licence variant over AGPL.

![django-salesforce-MIT-lic-free-usage](https://github.com/user-attachments/assets/c30905fb-d8a9-4ff8-9d44-e790267ec06f)

Nothing is limited by time, but by the installed versions of software. The latest Django version (that is in mainstream Django support) is available only with the enterprise license key or with the AGPL license. All Django versions after end of life and all development versions are free.

The license code looks like

    DJSF_LICENSE_KEY = "Your-Company-/-contact@email-//Something.BASE64.encoded=="

You add the key to Django settings similarly to other passwords. It is valid immediately and permanently for specified Django versions. Nothing is checked on the internet about validity. If you contribute regularly or contribute again one-time before the new minor django-salesforce is released then the key remains valid also in the new django-salesforce version for a new Django.


How to start:
Your company can start to sponsor regularly by $10 or more or one-time $80 and you ask me by email [hynek@sdb.cz](mailto:hynek@sdb.cz). I will send you the key next day.

Example: If you ask a key now and you send one-time $80 then your key can be used for Django 5.1.x and 4.2. 

Long-Term Support versions (Django LTS) will be free for the first 8 months of extended support or more. (exactly: Django 5.2 will be made free in django-salesforce 5.2 for Django <= 5.2.15) The rest of time requires some new sponsorship and install a new django-salesforce. A higher level of one-time sponsorship can be useful if you want a a LTS very easily for all patch updates and eventually do not need to update django-salesforce: The version 5.2 TLS will cost $240 at initially in April 2025 together with prepaid 6.0 and 6.1 or $160 in December 2025 also with 6.0 and 6.1 or $80 in August 2026 together with 6.1 (because 6.0 will be already free). If you pay two months before a new Django version you get a key that is valid also for the next set of versions.

Sponsorship is essential for sustainability of this project. <!-- The code asking for sponsorship can be shut down very easily or my colleague can remove it officially completely and release it as the last version of django-salesforce if for some unfortunate event I cannot continue. --> Your contribution is important.