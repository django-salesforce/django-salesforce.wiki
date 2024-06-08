A new django-salesforce version X.Y is released usually shortly before the same new minor Django version X.Y. Some patch versions X.Y.Z are released before a new minor X.Y+1. A patch version is backward compatible. It can however add new features or it can remove some very old Django or Python versions after their end of life. (The last removed versions were e.g. 6 years old.)

A stable Django version requires the same or a higher django-salesforce minor version so that the compatibility has already been verified. Development versions Django X.Y+1.alpha/beta/rc can be tested with django-salesforce X.Y.

Always exists one Django version that is available buring its extended support period that can be freely used with django-salesforce under MIT license. The latest Django version that is still in mainstream Django support is available only with an enterprise license key or with the AGPL license. Long-Term Support Django versions (LTS) are explained below. All versions after end of life remain free naturarely.

The license code looks like

    DJSF_LICENSE_KEY = "Your Company / contact@email //Something.BASE64.encoded=="

You add the key to Django settings similarly to other passwords. All spaces in the license key can be alternatively replaced by hyphens because it could be useful. The key is valid immediately and permanently for specified Django versions. Nothing is checked on the internet about validity. If you contribute regularly or contribute one-time again before the new minor django-salesforce is released then the key remains valid also in the new django-salesforce version for a new Django.

How to start:
Your company can start to sponsor regularly by $10 or more or one-time $80 and you ask me by email [hynek@sdb.cz](mailto:hynek@sdb.cz). I will send you the key next day.

Example: If you ask a key two months before 5.1 and you send $80 and nothing more then your key will be valid now for Django 5.0.x and all older and then for 5.1.x and all older

A special case are Long-Term Support versions (Django LTS). They are free only for 8 months of extended support. The rest requires to continue sponsoring and to update django-salesforce in the half of the LTS period or to start by a higher level of one-time sponsorship. Django 4.2 will be free between django-salesforce 5.1 and 5.2 (because I have promised it about 5.1 yet), preliminary until you update to Django 4.2.21. The version 5.2 TLS will be free immediately between 6.0 and 6.1 until approximately Django 5.2.15.

If you prefer LTS deployments with security updates of Django but without updating django-salesforce then you can sponsor by $240 every two years and you get another key for three version together e.g. 4.2, 5.0, 5.1.

A sponsorship is essential to the sustainability of this project. The code asking for sponsorship can be shut down very easily or my colleague can remove it officially completely and release probably the last version of django-salesforce if for some unfortunate event my support cannot continue. Your contribution is important.