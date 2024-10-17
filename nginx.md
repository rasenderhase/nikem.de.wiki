# Set up Nginx web server

See also https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-22-04

## set up firewall

The firewall has been set up in the [Hetzner cloud console](https://console.hetzner.cloud/projects/371555/firewalls).

|Protocol|Port|
|--------|----|
|TCP     |  22|
|ICMP    | all|
|TCP     | 443|
|TCP     |  80|

## install certbot

```
sudo apt install snapd
sudo snap install core; sudo snap refresh core
```

```
sudo snap install --classic certbot
```

## install nginx

See also https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04#step-5-–-setting-up-server-blocks-(recommended)

```
sudo apt install nginx
```

check running: 
```
systemctl status nginx
```

## add server block

add `nikem.de` web folder:
```
sudo mkdir -p /var/www/nikem.de/html
sudo chown -R $USER:$USER /var/www/nikem.de/html
sudo chmod -R 755 /var/www/nikem.de/
```

download current `index.html`:
```
/var/www/nikem.de/html$ curl -O https://rasenderhase.github.io/nikem.de/src/index.html
```

create server block:
```
sudo vi /etc/nginx/sites-available/nikem.de
```
... and add server block contents:
```
server {
        listen 80;
        listen [::]:80;

        root /var/www/nikem.de/html;
        index index.html index.htm index.nginx-debian.html;

        server_name nikem.de www.nikem.de;

        location / {
                try_files $uri $uri/ =404;
        }
}
```
enable server block:
```
sudo ln -s /etc/nginx/sites-available/nikem.de /etc/nginx/sites-enabled/
```

enable server names hash bucket size:
```
sudo vi /etc/nginx/nginx.conf
```
... and uncomment line `server_names_hash_bucket_size`.

check nginx configuration:
```
sudo nginx -t
```
restart nginx:
```
sudo systemctl restart nginx
```

## enable certbot

```
sudo certbot --nginx -d nikem.de -d www.nikem.de
```
output:
```
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Enter email address (used for urgent renewal and security notices)
 (Enter 'c' to cancel): andreas.knees@nikem.de

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.3-September-21-2022.pdf. You must
agree in order to register with the ACME server. Do you agree?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: Y

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Would you be willing, once your first certificate is successfully issued, to
share your email address with the Electronic Frontier Foundation, a founding
partner of the Let's Encrypt project and the non-profit organization that
develops Certbot? We'd like to send you email about our work encrypting the web,
EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: N
Account registered.
Requesting a certificate for nikem.de and www.nikem.de

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/nikem.de/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/nikem.de/privkey.pem
This certificate expires on 2024-06-30.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Successfully deployed certificate for nikem.de to /etc/nginx/sites-enabled/nikem.de
Successfully deployed certificate for www.nikem.de to /etc/nginx/sites-enabled/nikem.de
Congratulations! You have successfully enabled HTTPS on https://nikem.de and https://www.nikem.de

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
If you like Certbot, please consider supporting our work by:
 * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
 * Donating to EFF:                    https://eff.org/donate-le
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

list the certbot timer:
```
systemctl list-timers
```

# Ubuntu

## Software Update

```
sudo apt-get update;sudo apt-get dist-upgrade;sudo apt-get upgrade -y;sudo apt autoremove;sudo reboot
```

# Deployment with GitHub Action

## add the deployer user

add the user:
```
sudo adduser deploy_web
```

if needed later, change password of deploy_web:
```
sudo passwd deploy_web
```

generate the key pair on your local machine:
```
ssh-keygen -t rsa -b 4096 -C "andreas.knees@nikem.de" -f ~/.ssh/deploy_web_key
```

Upload the public key so that it is added to the `authorized_keys` on the server:
```
ssh-copy-id -i ~/.ssh/deploy_web_key.pub deploy_web@www.cloud-1.nikem.eu
```

Disable password authentication and other abilities for `deploy_web` user on the server:
```
sudo vi /etc/ssh/sshd_config
```
Add the lines:
```
Match User deploy_web
    PasswordAuthentication no
    ForceCommand internal-sftp
    ChrootDirectory /var/www
    AllowTcpForwarding no
    X11Forwarding no
```
Save the file and restart ssh:
```
sudo systemctl restart ssh
```

Remove `deploy_web` from standard `users` group:
```
sudo gpasswd -d deploy_web users
```

Assign right to write the static web folder:
```
sudo chown -R deploy_web:deploy_web /var/www
sudo chmod -R 755 /var/www
```

## On GitHub

... add the content of the private key to a repository secret (Settings > Secrets and variables > Actions, "New Repository Secret") named `DEPLOY_WEB_SSH_KEY`.

```
-----BEGIN OPENSSH PRIVATE KEY-----
[content of key]
-----END OPENSSH PRIVATE KEY-----
```

... add the known host:
```
ssh-keyscan www.cloud-1.nikem.eu
```
Copy the complete output into a GutHub repository secret named `KNOWN_HOSTS`.

... add the Action workflow in the repository in [.github/workflows/deploy.yml](https://github.com/rasenderhase/nikem.de/tree/main/.github/workflows/deploy.yml).