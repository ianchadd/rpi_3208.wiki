# Otree Documentation
[Official Otree Docs](https://otree.readthedocs.io/en/latest/)
# Collections of Otree Apps
[From Christian Koenig](https://ckgk.de/otree.htm)
# Helpful Issues on this repo
1. [How to define a function that can be used across all apps](https://github.com/ianchadd/rpi_3208/issues/231)
# Known Issues
## Debug (OTREE_PRODUCTION=0) can hide syntax issues when testing
1. Example: used hashlib module in an app (see _templates/_counting_task.html for an instance of using static _md5.js) and the django in line 76 was written as "src="{% static "/global/_md5.js" %}"". The / right before "global" is incorrect. When OTREE_PRODUCTION=0 (debug = True) for testing (on rpi-3208-testing heroku app), the code works just fine. But when you move to production (OTREE_PRODUCTION=1; rpi-3208 heroku app), it throws a ValueError because the slash prevents it from finding _md5.js.  