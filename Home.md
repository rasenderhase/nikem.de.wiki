Welcome to the nikem.de wiki!

# Dokku

### Create app `nikem`

```
$ dokku apps:create nikem
```

### Push to new dokku container

```
$ git remote add dokku dokku@cloud-1.nikem.eu:nikem
$ git push dokku
```

### Set up domain

```
$ dokku domains:add nikem www.nikem.de nikem.de
$ dokku domains:report nikem
=====> nikem domains information
       Domains app enabled:           true                     
       Domains app vhosts:            nikem.cloud-1.nikem.eu www.nikem.de nikem.de
       Domains global enabled:        true                     
       Domains global vhosts:         cloud-1.nikem.eu
```
Remove `nikem.cloud-1.nikem.eu`:
```
$ dokku domains:remove nikem.cloud-1.nikem.eu
```

### Set up routing

|Hostname    |points to|IP                  |
|------------|---------|--------------------|
|.nikem.de   |A        |116.203.65.244      |
|.nikem.de   |AAAA     |2a01:4f8:c0c:9b32::1|
|www.nikem.de|A        |116.203.65.244      |
|www.nikem.de|AAAA     |2a01:4f8:c0c:9b32::1|

### Set up redirect from www

install the plugin (if not already done):
```
$ dokku plugin:install https://github.com/dokku/dokku-redirect.git
```
establish the redirect:
```
dokku redirect:set nikem www.nikem.de nikem.de
```

### Set up HTTPS
Add certificate:
Use the Dokku [letsencrypt plugin](https://github.com/dokku/dokku-letsencrypt).

```
dokku config:set --no-restart nikem DOKKU_LETSENCRYPT_EMAIL=andreas.knees@nikem.de
dokku letsencrypt nikem

```

### Renew HTTPS certificate 
See solution in [dokku-redirect #30](/dokku/dokku-redirect/issues/30)
This should work automatically.

if not:
```
dokku redirect:unset nikem www.nikem.de
dokku letsencrypt:auto-renew nikem
dokku redirect:set nikem www.nikem.de nikem.de
```


