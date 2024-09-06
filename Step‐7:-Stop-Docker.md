## 1. Using `docker-compose` command
To stop services without removing them:
```
docker-compose stop
```

To stop and remove everything (containers, networks, volumes):
```
docker-compose down
```

## 2. Using `docker` command
Stop the Existing Container:
```
docker stop mymohes-api
```

Remove the Existing Container:
```
docker rm mymohes-api
```