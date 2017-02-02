To restart the mongod server:
`sudo service mongod restart`

To stop the site:
`sudo service nginx stop`

To restart the site:
`sudo service nginx restart`

To do a quick reload of Bottle/UWSGI (for code changes to model or app.py)
`sudo touch /etc/uwsgi/reboot`

To edit the NGINX site configuration (development server only):
`/usr/scripts/manage_nginx_config/`
Edit the file config-input; all production-only directives should go in the production block, all development-only directives should go in the development block. Run `/usr/scripts/manage_nginx_config/generateFiles.py` to put output in out folder. Deploy these files onto dev and production as needed.

#### Deployments
Full deployment: to deploy, first ensure that the dev branch of WebVoteView is pulled into master, and then connect to the production server and run as root:
`/var/www/DEPLOY`

Patch deployment: connect to the production server and run as root `/var/www/DEPLOY_HOURLY` (there should be a cron job doing this already)
