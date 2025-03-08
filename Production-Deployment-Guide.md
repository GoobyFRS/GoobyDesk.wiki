## Debian 12 Setup Process

This document will guide you through the process of deploying GoobyDesk for production use on a VPS. This has been tested on Linode and Oracle OCI.

I will not be providing security or basic setup guidance. Your VPS maintenance is on you.

```shell
sudo mkdir /your/desired/path
sudo chown caddy /your/desired/path
cd /your/desired/path
git clone https://github.com/GoobyFRS/GoobyDesk.git
cd /var/www/GoobyDesk
cp example-env .env
cp example-employee.json employee.json
cp example-tickets.json tickets.json
touch goobyDesk.log
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**BEFORE YOU CONTINUE FORWARD YOU SHOULD ASSIGN CORRECT VARIABLE IN THE DOTENV (.env) FILE AND UPDATE employee.json WITH THE DESIRED LOGIN CREDENTIALS**

**RUN THE APPLICATION AS IS TO ENSURE NO ERRORS APPEAR IN THE TERMINAL** ```python3 ./app.py``` **CTRL+C** to quit.

**VALIDATE GUNICORN WORKS** ```gunicorn --bind 127.0.0.1:8000 app:app```**CTRL+C** to quit.

**NOW YOU MAY CONTINUE**

### Gunicorn Setup

Create a systemd service for Gunicorn. By default Gunicorn will use port 8000.

```sudo touch /etc/systemd/system/goobydesk.service```

Add the following content.

```shell
[Unit]
Description=Gunicorn Instance serving GoobyDesk
After=network.target

[Service]
User=yourUsername
Group=www-data
WorkingDirectory=/your/desired/path/GoobyDesk
Environment="PATH=/your/desired/path/GoobyDesk/venv/bin"
ExecStart=/your/desired/path/GoobyDesk/venv/bin/gunicorn -w 3 -b 127.0.0.1:8000 app:app

[Install]
WantedBy=multi-user.target
```

### Caddy Setup

Append the following to your Caddyfile

```shell
subdomain.example.tld {
        reverse_proxy 127.0.0.1:8000
}
```

### Troubleshooting

- ```sudo systemctl status goobydesk.service```
- ```sudo systemctl stop goobydesk.service```
- ```sudo systemctl start goobydesk.service```
- ```sudo systemctl restart goobydesk.service```

### How To Update Production to latest version

```shell
/your/desired/path/GoobyDesk
sudo systemctl stop goobydesk.service
git pull origin main
sudo systemctl start goobydesk.service
sudo systemctl status goobydesk.service
```
