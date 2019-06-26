# git repos 
`https://github.com/wncc/IITBapp` cloned at `/home/ubuntu/instiapp`  \
`https://github.com/go-xunk/iitb-app-deploy` cloned at `/var/www/instiapp`

# virtualenv
Located at `/home/ubuntu/instiapp/instienv`. Dependencies installed initially with `pip`.

# uwsgi
uwsgi is installed globally with nginx.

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

# celery
Celery is automatically installed in virtualenv. RabbitMQ to be installed beforehand with `apt` on Ubuntu or similar.

### `/etc/systemd/system/celery.service`
```ini
[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
User=ubuntu
Group=ubuntu
EnvironmentFile=/etc/conf.d/celery
WorkingDirectory=/home/ubuntu/instiapp
ExecStart=/bin/bash -c '${CELERY_BIN} multi start ${CELERYD_NODES} \
  -A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
  --logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'
ExecStop=/bin/bash -c '${CELERY_BIN} multi stopwait ${CELERYD_NODES} \
  --pidfile=${CELERYD_PID_FILE}'
ExecReload=/bin/bash -c '${CELERY_BIN} multi restart ${CELERYD_NODES} \
  -A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
  --logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'

[Install]
WantedBy=multi-user.target
```

### `/etc/conf.d/celery`
```ini
CELERYD_NODES="w1"

# Absolute or relative path to the 'celery' command:
CELERY_BIN="/home/ubuntu/instiapp/instienv/bin/celery"

# App instance to use
CELERY_APP="backend"

# Django production settings
DJANGO_SETTINGS_MODULE="backend.settings_prod"

# How to call manage.py
CELERYD_MULTI="multi"

# Extra command-line arguments to the worker
CELERYD_OPTS="--time-limit=300 --concurrency=4"

# - %n will be replaced with the first part of the nodename.
# - %I will be replaced with the current child process index
#   and is important when using the prefork pool to avoid race conditions.
CELERYD_PID_FILE="/var/run/celery/%n.pid"
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_LOG_LEVEL="INFO"
```

# PostgreSQL
Installed locally with any username-password combination and one database set in `settings_prod.py`. Run migrations after setting database initially or restore from old dump.

# Webhook
### `/home/ubuntu/webhook/redeploy-iitb.sh`
```bash
cd /home/ubuntu/instiapp
sudo bash << EOF
source instienv/bin/activate
git pull
pip install -r requirements.txt
python manage.py migrate --settings=backend.settings_prod
python manage.py collectstatic --settings=backend.settings_prod --noinput
touch uwsgi.ini
service celery restart
service nginx restart
EOF
```

### `/home/ubuntu/webhook/angular-redeploy.sh`
```bash
cd /var/www/instiapp
sudo git pull
```

# nginx
