# Commands

Starting containers
> - `-d` parameter defining that containers will be stared on the background (you will not see detailed info)
> - `--build` build images before starting, `<service_name>` for selected image
```
docker-compose up
```

Killing containers
```
docker-compose down
```

List all contaiers
```
docker-compose ps
```

Joining selected container
> you can join php or even mysql container
```
docker exec -it 'container name' bash
```

# Shortcuts
- `&&` = AND, it is used for calling multiple commands

> The important thing to remember with the && operator is that the command after the operator only runs if the command before it is successful

- `-y` = `--yes`, it is used for `Do you want to continue? [Y/n]` message

# Tags

## Version

version of (docker) compose file
> source: [docker docs](https://docs.docker.com/compose/compose-file/compose-versioning/)

## Volumes

- share data between the host and the docker container and ensure data consistency between

### Type of volumes
- `delegated` when the host performs changes, the container is in read only mode
- `cached` when docker container performs changes, host is in read only mode
- `default`

> source: [stackoverflow](https://stackoverflow.com/questions/43844639/how-do-i-add-cached-or-delegated-into-a-docker-compose-yml-volumes-list)

### Usefull PHP image volumes

`./docker/apache:/etc/apache2//sites-enabled`
- mounting root [virtual host](https://www.techopedia.com/definition/1618/virtual-host-vhost) (vhost) file to container [sites enabled](https://geek-university.com/sites-enabled-directory/) (overwriting)
> `/etc/apache2/sites-enabled/000-default.conf` path to default apache config file

`./:/var/www/html`
- mounting container to root
> care of used order

`./docker/apache/log:/var/log/apache2`
- mounting apache logs to root

## Depends on

## Network

## Restart

## Environment

## Labels

## Image

## Command

## Ports