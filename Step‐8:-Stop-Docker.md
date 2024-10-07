## 1. Using `docker-compose` command
To stop services without removing them:
```
docker-compose stop

OR

docker-compose -f zhamri-rtc-metrics-sqlserver.yml stop
```

To stop and remove everything (containers, networks, volumes):
```
docker-compose down

OR

docker-compose -f zhamri-rtc-metrics-sqlserver.yml down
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

To stop all running Docker containers
```
docker stop $(docker ps -q)
```

To remove all stopped containers after stopping them
```
docker rm $(docker ps -a -q)
```