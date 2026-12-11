# Docker Desktop Web App

A small static web page served from an NGINX container.

## Build and run

From this directory, build the image and start the container:

```sh
docker build -t dsce-app .
docker run -d -p 8080:80 --name dsce-container dsce-app
```

Open [http://localhost:8080](http://localhost:8080) to view the page.

## Verify and clean up

Check the image and running container with `docker images` and `docker ps`. When finished, stop and remove the container:

```sh
docker stop dsce-container
docker rm dsce-container
```
