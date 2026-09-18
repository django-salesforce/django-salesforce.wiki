The release cycle follows the minor releases of Django. Every specific Django version requires the same or higher django-salesforce minor version because almost every new Django requires several non-trivial fixes in django-salesforce. That ensures that compatibility is verified. A new django-salesforce version X.Y should be released usually shortly before the same new minor Django version X.Y. Some patch versions X.Y.Z are released before a new minor X.Y+1. Patch versions are backward compatible. They can add new features. Obsoleted versions of Django and Python that have exceeded their lifespan are never removed before the next minor version of django-salesforce, although they can be removed in a later patch version.

## Supported versions

All versions of Django supported by djangoproject.com are supported by django-salesforce. The last Django versions are available with MIT permissive license for sponsors or by package django-salesforce-agpl with AGPL restrictive license for anybody. The previous Django version that already entered to extended support is freely available. (See the timelines of Django "extended support" in Django documentation, chapter [Versions supported](https://www.djangoproject.com/download/#supported-versions). LTS versions are free only for the first half of their very long extended support period.

The light blue areas in the following graph indicate the timeline which versions of Django are freely available with the current version of Django-salesforce under the MIT license. All versions are usable with the enterprise license key or under the AGPL license.

![django-salesforce-MIT-lic-free-usage](https://github.com/user-attachments/assets/c30905fb-d8a9-4ff8-9d44-e790267ec06f)

For example Django 5.2 LTS became freely available in django-salesforce 6.0 for Django <=&nbsp;5.2.17. Django 6.0 will become freely available in django-salesforce 6.1. (approximately at the same time as Django 5.2.17 was released) Django 6.1 will be free in django-salesforce 6.2; Django 6.2 <=&nbsp;6.2.19 will be free in django-salesforce 2028 and also Django 5.2 LTS will become free again. Nothing is limited by time, only by the installed versions of software. All development Django versions (alpha, beta, rc) and versions after end of life are free. All versions are free also with the restrictive AGPL license.

The license key looks like

    DJSF_LICENSE_KEY = "Your-Company-/-contact@email-//Something.encoded=="

You add the key to Django settings similarly to other passwords. It is valid immediately, permanently for specified Django versions. Nothing is checked on the internet about validity. 
The license key will be invalidated in a future version of django-salesforce once regular sponsorship ends, or if a one-time sponsorship is not followed later by a request for subsequent versions.

Quickstart:
Your company can start to sponsor monthly by $10 or one-time $80 for Django 6.1 or $200 for a LTS version plus two following short term versions. Then ask me by email [hynek@sdb.cz](mailto:hynek@sdb.cz). I will send you the key next day.

Your sponsorship is essential for sustainability of this project. <!-- The code asking for sponsorship can be shut down very easily or my colleague can remove it officially completely and release it as the last version of django-salesforce if for some unfortunate event I cannot continue. -->