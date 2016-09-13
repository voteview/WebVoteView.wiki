We should keep track of the versions we are running, the current versions, whether the framework is supported or deprecated by its developers, and what our upgrade path is.

VERSION NUMBERS AS OF **2016-09-13**

### OS
- [Ubuntu](http://www.ubuntu.com/). We are running v14.04.5 LTS 2016-08-04. **END OF LIFE APRIL 2019 IMPORTANT**. Current release v16.04.1 2016-07-21.

### Services
- [nginx](https://nginx.org/en/) (web server). We are running v1.4.6 2014-03-04. Current is v1.11.4 2016-09-13. Upgrade through apt. 
- uwsgi (how nginx runs Python scripts)
- Bottle (templating system and web layer for python)
- Python (scripts and execution
- MongoDB (Database layer)
- Let's Encrypt (HTTPs)
- Github (code backup and deployment)

### Javascript Frameworks
- [bootstrap](https://github.com/twbs/bootstrap). We are running v3.2.0 2014-06-26, current v3.3.7 2016-07-25.
- [clipboard.js](https://github.com/zenorocha/clipboard.js/). We are running v1.5.12 2016-06-09, which is the current version.
- [crossfilter](https://github.com/crossfilter/crossfilter) -- do not confuse with the deprecated square crossfilter. We are running v1.3.7 2013-12-03, current either v1.3.14 2016-06-09 or v1.4.0-alpha.06 2016-05-17.
- [d3](https://github.com/d3/d3). We are running v3.55 2015-02-10, current v4.2.3 2016-09-13.
- [dc.js](https://github.com/dc-js/dc.js). We are runnning v2.00-beta.11 2015-06-01, current v2.00-beta.26 2016-02-11.
- [jquery](https://github.com/jquery/jquery). We are running v1.11.1 2014-05-01, current either v1.12.4 2016-05-20 or v3.1.0 2016-07-07 (look into this, I think there are probably backwards incompatible upgrades).
- [js-cookie](https://github.com/js-cookie/js-cookie). We are running v2.1.2 2016-05-28, current v2.1.3 2016-09-01.
- [d3-queue](https://github.com/d3/d3-queue). We are running v1.0.4 2013-04-06, current v3.0.3 2016-08-15.
- [topojson](https://github.com/mbostock/topojson). We are running v1.4.2 2013-09-27, current v1.6.27 2016-09-07.
- [bootstrap-slider](https://github.com/seiyria/bootstrap-slider). We are running v7.1.1 2016-05-26, current v9.2.0 2016-08-25.