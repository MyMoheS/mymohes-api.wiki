Go to the directory which has the `docker-compose.yml`
```
docker-compose up -d

OR

docker-compose -f custom-compose-uum.yml up -d
```

## OR

To start the container for the first time, use the following command:
```
docker run -d ... (The template of the command will be provided) 
```

After the container has been created, you don't need to rerun the long command again. You can simply start the stopped container using:
```
docker start uum_mymohes-api
```