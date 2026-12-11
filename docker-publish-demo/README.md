# Publish a Docker Image

A small static web page packaged in an NGINX image and published to Docker Hub.

## Build and publish

Create a public Docker Hub repository named `dsce-app`, then sign in:

```sh
docker login
```

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username in the commands below:

```sh
docker build -t YOUR_DOCKERHUB_USERNAME/dsce-app:latest .
docker push YOUR_DOCKERHUB_USERNAME/dsce-app:latest
```

Confirm the `latest` tag appears in the Docker Hub repository. Then pull and run the published image:

```sh
docker pull YOUR_DOCKERHUB_USERNAME/dsce-app:latest
docker run -d -p 8081:80 YOUR_DOCKERHUB_USERNAME/dsce-app:latest
```

Open [http://localhost:8081](http://localhost:8081) to view the page. Check the running container with `docker ps`.
