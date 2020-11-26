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
