# uwsgi
### `/etc/rc.local`
```sh
/usr/local/bin/uwsgi --emperor /etc/uwsgi/vassals --uid www-data --gid www-data --daemonize /var/log/uwsgi/uwsgi-emperor.log
```

### `/etc/uwsgi/vassals/uwsgi.ini`
This file is a link to `/home/ubuntu/instiapp/uwsgi.ini`
```ini
# uwsgi.ini file
[uwsgi]

# Django-related settings
# the base directory (full path)
chdir           = /home/ubuntu/instiapp
# Django's wsgi file
module          = backend.wsgi
# the virtualenv (full path)
home            = /home/ubuntu/instiapp/instienv

# process-related settings
# master
master          = true
# maximum number of worker processes
processes       = 6
# the socket (use the full path to be safe
socket          = /var/www/socket/instiapp.sock
# ... with appropriate permissions - may be needed
# chmod-socket    = 664
# clear environment on exit
vacuum          = true
```