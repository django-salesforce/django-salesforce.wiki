The release cycle follows the minor releases of Django. Every specific Django version requires the same or higher django-salesforce minor version because almost every new Django requires several non-trivial fixes in django-salesforce. That ensures that compatibility is verified. A new django-salesforce version X.Y should be released usually shortly before the same new minor Django version X.Y. Some patch versions X.Y.Z are released before a new minor X.Y+1. Patch versions are backward compatible. They can add new features. Obsoleted versions of Django and Python that have exceeded their lifespan are never removed before the next minor version of django-salesforce, although they can be removed in a later patch version.

## Supported versions

All versions of Django supported by djangoproject.com are supported by django-salesforce. New versions are available with MIT license for sponsors or with django-salesforce-agpl with AGPL license for anybody. The previous Django version that already entered extended support is freely available. (See the term "extended support" and its timeline in Django documentation in the chapter [Versions supported](https://www.djangoproject.com/download/#supported-versions). LTS versions are free only for the first half of their very long extended support period. For example Django 5.2 LTS became freely available after the release django-salesforce 6.0 but only before Django 5.2.17 because Django 6.0 will became freely available approximately at the same time.
The light blue areas in the following graph indicate the timeline which versions of Django are freely available with the current version of Django-salesforce under the MIT license. All versions are usable with the enterprise license code or under the AGPL license.

![django-salesforce-MIT-lic-free-usage](https://github.com/user-attachments/assets/c30905fb-d8a9-4ff8-9d44-e790267ec06f)

Nothing is limited by time, only by the installed versions of software. All development Django versions (alpha, beta, rc) and versions after end of life are free.

The license code looks like

    DJSF_LICENSE_KEY = "Your-Company-/-contact@email-//Something.encoded=="

You add the key to Django settings similarly to other passwords. It is valid immediately and permanently for specified Django versions. Nothing is checked on the internet about the validity. A license key can be disabled in a new django-salesforce if you stop to contribute monthly or or if the promised period after a one-time sponsorship expires without early renewal.

How to start:
Your company can start to sponsor regularly by $10 or more or one-time $80 and you ask me by email [hynek@sdb.cz](mailto:hynek@sdb.cz). I will send you the key next day.

Example: If you send one-time $80 now (shortly before django-salesforce 6.0 or after the release) then you can use Django 6.0 and 5.2 <= 5.2.14. If you send $200 then your key is valid for whole 5.2 LTS and for 6.0 and future 6.1.

Your sponsorship is essential for sustainability of this project. <!-- The code asking for sponsorship can be shut down very easily or my colleague can remove it officially completely and release it as the last version of django-salesforce if for some unfortunate event I cannot continue. -->