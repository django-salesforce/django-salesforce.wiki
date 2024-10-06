A new django-salesforce version X.Y is released usually shortly before the same new minor Django version X.Y. Some patch versions X.Y.Z are released before a new minor X.Y+1. Patch versions are backward compatible. They can however add new features or they can remove some very old versions of Django or Python after their end of life. (Versions removed recently were 6 years old.)

A stable Django version requires the same django-salesforce minor version or higher. so that the compatibility has already been verified. New development Django versions can be tested with the previous django-salesforce, e.g. Django 5.2.alpha/beta/rc can be tested with django-salesforce 5.1.

Exactly one Django version in its extended support period can be freely used with django-salesforce under MIT license. The latest Django version (that is in mainstream Django support) is available only with the enterprise license key or with the AGPL license. Long-Term Support Django versions (LTS) are explained below. All Django versions after end of life and all development versions are free.

The license code looks like

    DJSF_LICENSE_KEY = "Your Company / contact@email //Something.BASE64.encoded=="

You add the key to Django settings similarly to other passwords. All spaces in the license key can be alternatively replaced by hyphens because it could be useful. The key is valid immediately and permanently for specified Django versions. Nothing is checked on the internet about validity. If you contribute regularly or contribute one-time again before the new minor django-salesforce is released then the key remains valid also in the new django-salesforce version for a new Django.

How to start:
Your company can start to sponsor regularly by $10 or more or one-time $80 and you ask me by email [hynek@sdb.cz](mailto:hynek@sdb.cz). I will send you the key next day.

Example: If you ask a key now and you send one-time $80 then your key can be used for Django 5.1.x and 4.2. 

Future Long-Term Support versions (Django LTS) are a special case. They will be free for more than half of their life: for the first 8 months of extended support and the last 12 months. (exactly: Django 5.2 will be made free in django-salesforce 5.2 for Django <= 5.2.15) The rest of time requires a monthly sponsoring or a higher level of one-time sponsorship: The version 5.2 TLS will cost $240 at initially in April 2025 together with prepaid 6.0 and 6.1 or $160 in December 2025 also with 6.0 and 6.1 or $80 in August 2026 together with 6.1 (because 6.0 will be already free). If you pay two months before a new Django version you get a key that is valid also for the next set of versions.

Django version 4.2 LTS starts to be free with django-salesforce 5.2. Version Django 5.2 will be free with django-salesforce 6.0 until Django 5.2.15 or until you install Django > 5.2.15 released after at least until August 15, 2026, what happens later. It will be free again with django-salesforce 6.2.

Sponsorship is essential for sustainability of this project. <!-- The code asking for sponsorship can be shut down very easily or my colleague can remove it officially completely and release it as the last version of django-salesforce if for some unfortunate event I cannot continue. --> Your contribution is important.