A new django-salesforce version X.Y is released usually shortly before the same new minor Django version X.Y. Some patch versions X.Y.Z are released before a new minor X.Y+1. A patch version is backward compatible. It can add new features or it can remove some very old Django or Python versions after they are unsupported by their developers.

A stable Django version requires the same or a higher django-salesforce minor version so that the compatibility has already been verified. Development versions Django X.Y+1.alpha/beta/rc can be tried with django-salesforce X.Y.

Always exists one Django version that is available in its extended support period that can be freely used with django-salesforce under MIT license, but the latest version in mainstream Django support is available only with an enterprise license key or with the AGPL license. Long-Term Support Django versions (LTS) are explained later. (All versions after end of life remain free.)

The license code looks like

    DJSF_LICENSE_KEY = "Your Company / contact@email //Something.BASE64.encoded=="

You add the key to Django settings similarly to other passwords. (All spaces in the license key can be alternatively replaced by hyphens. That could be useful.) The key is valid immediately and permanently for specified Django versions. Nothing would be checked on the internet. If you contribute regularly or contribute one-time again before the new minor django-salesforce is released then the key remains valid also in the new django-salesforce version for newer Django.

How to start:
Your company can start to sponsor regularly by $10 or more or one-time $80 and you ask me by email [hynek@sdb.cz](mailto:hynek@sdb.cz). I will send you the key next day.

A special case are Long-Term Support versions (Django LTS). They are free only for 8 months of extended support. The rest requires to continue sponsoring and to update django-salesforce in the half of the LTS period or to start by a higher level of one-time sponsorship. Django 4.2 will be free between django-salesforce 5.1 and 5.2 (because I have promised 5.1 yet), preliminary until Django 4.2.21. The version 5.2 TLS will be free immediately between 6.0 and 6.1 until approximately Django 5.2.15.