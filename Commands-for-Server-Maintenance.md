To restart the mongod server:
`sudo service mongod restart`

To stop the site:
`sudo service nginx stop`

To restart the site:
`sudo service nginx restart`

To do a quick reload of Bottle/UWSGI (for code changes to model or app.py)
`sudo touch /etc/uwsgi/reboot`

To deploy, connect to the production server and run as root:
`/var/www/DEPLOY`

To edit the NGINX site configuration (development server only):
`/usr/scripts/manage_nginx_config/`
Edit the file config-input; all production-only directives should go in the production block, all development-only directives should go in the development block. Run `/usr/scripts/manage_nginx_config/generateFiles.py` to put output in out folder. Deploy these files onto dev and production as needed.
