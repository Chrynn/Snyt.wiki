## Volumes

Type of volumes
- `delegated`
- `cached`
- `default`

PHP image volumes

`./docker/apache:/etc/apache2//sites-enabled`
- mounting root [virtual host](https://www.techopedia.com/definition/1618/virtual-host-vhost) (vhost) file to container [sites enabled](https://geek-university.com/sites-enabled-directory/) (overwriting)
> `/etc/apache2/sites-enabled/000-default.conf` path to default apache config file

`./:/var/www/html`
- mounting container to root

`./docker/apache/log:/var/log/apache2`
- mounting apache logs to root