# CodeAlpha Docker Web Server

## Project Overview

This project was completed as part of the CodeAlpha DevOps Internship.

The objective of this project is to deploy and manage a web server inside a Docker container. The project demonstrates Docker containerization, web server deployment, container lifecycle management, basic monitoring, and troubleshooting.

## Task

**Task 4: Web Server using Docker**

## Tools Used

* Docker
* Nginx
* HTML
* CSS
* Git
* GitHub
* Visual Studio Code

## Project Structure

```text
CodeAlpha_DockerWebServer/
│
├── index.html
├── Dockerfile
├── .dockerignore
├── README.md
└── screenshots/
```

## How the Project Works

This project uses the official lightweight Nginx Alpine image as the base image.

The custom `index.html` file is copied into the default Nginx web server directory inside the Docker container. When the container starts, Nginx serves the web page on port 80 inside the container.

The container port is mapped to port 8080 on the local machine, allowing the web server to be accessed in the browser using:

```text
http://localhost:8080
```

## Dockerfile Explanation

```dockerfile
FROM nginx:alpine
```

This uses the lightweight Nginx image as the base image.

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

This copies the project web page into the default Nginx web server directory.

```dockerfile
EXPOSE 80
```

This documents that the container listens on port 80.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

This starts the Nginx server in the foreground when the container runs.

## Build the Docker Image

```bash
docker build -t codealpha-docker-webserver .
```

## Run the Docker Container

```bash
docker run -d -p 8080:80 --name codealpha-webserver codealpha-docker-webserver
```

## Check Running Containers

```bash
docker ps
```

## Open the Web Server in Browser

```text
http://localhost:8080
```

## View Container Logs

```bash
docker logs codealpha-webserver
```

## Stop the Container

```bash
docker stop codealpha-webserver
```

## Start the Container Again

```bash
docker start codealpha-webserver
```

## Show All Containers

```bash
docker ps -a
```

## Remove the Container

```bash
docker rm codealpha-webserver
```

## Troubleshooting

### Issue: Dockerfile cannot be empty

This happens when the Dockerfile has no content or has not been saved.

Fix:

```bash
cat Dockerfile
```

If it returns nothing, add the Dockerfile content again and save the file.

### Issue: Container name already exists

If the container name already exists, remove the old container:

```bash
docker rm -f codealpha-webserver
```

Then run the container again.

### Issue: Port 8080 is already in use

Use another port, such as 9090:

```bash
docker run -d -p 9090:80 --name codealpha-webserver codealpha-docker-webserver
```

Then open:

```text
http://localhost:9090
```

### Issue: Web page does not open

Check if the container is running:

```bash
docker ps
```

Check the container logs:

```bash
docker logs codealpha-webserver
```

Restart the container:

```bash
docker restart codealpha-webserver
```

## Screenshots

The `screenshots` folder contains evidence of the project execution, including:

* Docker image build success
* Web server running in the browser
* Running container details
* Container logs
* Container lifecycle commands

## What I Learned

Through this project, I learned how to:

* Create a Dockerfile
* Build a Docker image
* Run a Docker container
* Serve a web page using Nginx inside Docker
* Map container ports to host machine ports
* Check running containers
* View container logs
* Stop, start, and manage containers

## Author

Adeboye oluwatoyin
