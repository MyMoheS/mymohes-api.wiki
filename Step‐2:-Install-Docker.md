## Download Docker

Docker Desktop
1. https://www.docker.com/products/docker-desktop/
1. https://docs.docker.com/desktop/install/windows-install/

Docker Engine (for Server)
1. https://docs.docker.com/engine/install/
1. https://docs.docker.com/engine/install/ubuntu/

## Installing docker on ubuntu (07/09/2024)
```
apt-get update

apt-get install ca-certificates curl

install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

chmod a+r /etc/apt/keyrings/docker.asc

echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

apt-get update

apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Check docker status
```
systemctl status docker
```

## Check docker info
```
docker info
```

## Check docker version

```
docker --version
```
>Docker version 24.0.6, build ed223bc

## Check docker-compose version
```
docker-compose --version
```
>Docker Compose version v2.23.0-desktop.1

## Test
```
docker run hello-world
```