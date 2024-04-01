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