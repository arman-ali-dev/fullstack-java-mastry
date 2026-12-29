#### 1. What is Docker and containerization?

Docker is a platform used to build, package, and run applications inside containers.
<br>
Containerization is the process of packaging an application along with its dependencies into an isolated environment called a container.

---

#### 2. What is a Docker Container?

A Docker Container is a lightweight and isolated environment used to run an application along with its required dependencies.
<br>
It is a running instance of a Docker Image.

---

#### 3. What Is the Difference Between a Docker Image and a Docker Container?

A Docker Image is a read-only template that contains an application and its required dependencies. It is used to create containers.
<br>
On the other hand, a Docker Container is a running instance of a Docker Image where the application actually executes.

---

#### 4. What are the Features of Docker?

1. Scalability: We can create multiple containers to handle increasing application traffic.
2. Fast Deployment: Containers can be started and deployed quickly.
3. Version Control: Docker images support different versions using tags.

---

#### 5. Explain the components of docker.

Docker has several important components that work together to build, distribute, and run applications.

1. Docker Client: It allows users to interact with Docker using commands.
2. Docker Daemon: It manages Docker operations, such as building images and running containers.
3. Docker Image: It is a read-only template used to create containers.
4. Docker Container: It is a running instance of a Docker image.
5. Docker Registry: It stores and distributes Docker images. Docker Hub is a popular example.
6. Dockerfile: It contains instructions to build a Docker image.
7. Docker Volume: It is used to persist data outside the container's writable layer.
8. Docker Network: It allows containers to communicate with each other.

---

#### 6. Can you tell what is the functionality of a Hypervisor?

A hypervisor is a software that creates and manages multiple virtual machines on a single physical machine.
<br>
Its main functionality is to allocate hardware resources such as CPU, RAM, and storage to different virtual machines.

---

#### 7. Difference between Docker and Virtualization?

Virtualization creates multiple virtual machines using a hypervisor. Each virtual machine has its own operating system, which requires more resources.
<br>
On the other hand, Docker uses containerization. So containers are lightweight and they can start faster.

---

#### 8. What Are the States of a Docker Container?

A Docker container has five commonly used states:

1. Created: The container is created but has not started yet.
2. Running: The container is actively executing its main process.
3. Paused: The container's processes are temporarily frozen.
4. Stopped or Exited: The container's main process has finished or been stopped.
5. Restarting: The container is in the process of restarting.

We can check container states using the docker ps -a command.

---

#### 9. What Is a Dockerfile?

A Dockerfile is a text file that contains a set of instructions to build a Docker image.
<br>
It defines the base image, working directory, application files, dependencies, and the command to run the application.

---

#### 10. What Is the Difference Between CMD and ENTRYPOINT?

CMD and ENTRYPOINT are Dockerfile instructions used to define what happens when a container starts.
<br>
The main difference is that CMD provides default commands or arguments, which can be overridden at runtime.
<br>
ENTRYPOINT defines the main executable of the container. Runtime arguments are normally passed to it instead of replacing it.

---

#### 11. What Is the Difference Between ARG and ENV Instructions in a Dockerfile?

ARG and ENV are used to define variables in a Dockerfile, but they have different purposes.
<br>
ARG is used to define build-time variables. We can pass values to ARG using the --build-arg option during the Docker build process.
<br>
ENV is used to define environment variables that are available during the image build and inside the running container.

---

#### 12. Why do we use base image?

A base image is the starting point of a Docker image.
<br>
We use a base image to get a pre-configured environment, such as an operating system, runtime, and required system libraries.
<br>
It saves time because we don't need to install and configure everything manually.

---

#### 13. What Is the Difference Between ADD and COPY in a Dockerfile?

Both ADD and COPY are Dockerfile instructions used to copy files and directories into a Docker image.
<br>
The main difference is that COPY only copies files and directories, whereas ADD provides additional functionality.
<br>
ADD can automatically extract supported local tar archives and download files from remote URLs.

---

#### 14. What Is the Docker Build Context, and What Is the Purpose of a .dockerignore File?

Docker build context is the set of files and directories that are made available to Docker during the image build process.
<br>
For example, when we run docker build -t my-app ., the current directory becomes the build context.
<br>
A .dockerignore file is used to exclude unnecessary files and directories from the build context.

---

#### 15. How Do You Create a Multi-Stage Build in Docker?

A multi-stage build is a Docker technique that allows us to use multiple FROM instructions in a single Dockerfile.
<br>
It is mainly used to reduce the size of the final Docker image.
<br>
In the first stage, we build the application using tools like Maven and JDK.
<br>
In the second stage, we use a lightweight runtime image and copy only the generated application artifact from the first stage.
<br>
For example, in a Spring Boot application, we can build the JAR file using Maven in the first stage and run it using a Java runtime image in the second stage.

---

#### 16. What Are the Best Practices to Reduce Docker Image Size?

There are several best practices to reduce Docker image size:

1. Use lightweight base images instead of heavy images.
2. Use multi-stage builds to separate the build environment from the runtime environment.
3. Use a .dockerignore file to exclude unnecessary files from the build context.
4. Remove unnecessary dependencies and packages.
5. Copy only the required application files into the final image.
6. Use specific base image versions for consistent builds.

---

#### 17. What is Docker Hub?

Docker Hub is online repository used to store, manage, and share Docker images.
<br>
It allows developers to download existing images and upload their own images.

---

#### 18. What Is the Difference Between a Docker Registry and Docker Hub?

A Docker Registry is a service used to store, manage, and distribute Docker images.
<br>
Docker Hub is a cloud-based Docker Registry provided by Docker.

---

#### 19. Can a Paused Container Be Removed From Docker?

Yes, we can also forcefully remove a paused container using the docker rm -f command.

---

#### 20. What Is the Difference Between docker rm and docker rmi?

The docker rm command is used to remove Docker containers, whereas the docker rmi command is used to remove Docker images.

---

#### 21. Describe the Lifecycle of a Docker Container.

The main stages are:

1. Created: The container is created but not started.
2. Running: The container starts executing its main process.
3. Paused: The container's processes are temporarily frozen.
4. Stopped or Exited: The container's main process has stopped.
5. Removed: The container is permanently deleted.

---

#### 22. What is Docker Client?

Docker Client is a command-line interface that allows users to interact with Docker.
<br>
It sends commands to the Docker Daemon, which performs operations such as creating, running, stopping, and removing containers.

---

#### 23. What is Docker Daemon?

Docker Daemon is a background service that manages Docker objects such as containers, images, networks, and volumes.

---

#### 24. How Do the Docker Daemon and the Docker Client Communicate With Each Other?

Docker Client and Docker Daemon communicate with each other through the Docker Engine API, which is based on REST APIs.
<br>
For example, when we execute the docker run nginx command, the Docker Client sends an API request to the Docker Daemon.

---

#### 25. Where Are Docker Volumes Stored?

Docker volumes are stored on the Docker host machine's filesystem, not inside the container.
<br>
We can use the docker volume inspect command to find the exact storage location of a volume.

---

#### 26. What Is the Difference Between Docker Volumes, Bind Mounts, and tmpfs Mounts?

Docker provides three main types of mounts: Volumes, Bind Mounts, and tmpfs Mounts.

1. Volumes: These are managed by Docker and are used to store persistent data. They remain available even after the container is removed.
2. Bind Mounts: These connect a specific file or directory from the host machine to a container. They are commonly used during development.
3. tmpfs Mounts: These store temporary data in the host's memory instead of persistent storage. The data is lost when the container stops or restarts.

---

#### 27. How Do You Share Data Between Containers in Docker?

We can share data between Docker containers using Docker Volumes or Bind Mounts.
<br>
First, we create a Docker Volume and then mount the same volume into multiple containers.

---

#### 28. What Is the Difference Between a Docker Image and a Layer?

A Docker image is a read-only template that contains everything required to run an application, such as code, dependencies, libraries, and configuration.
<br>
A Docker layer is an individual part of that image, created by Dockerfile instructions.

---

#### 29. How Does Docker's Build Cache Work?

When Docker builds an image, it checks whether the result of an instruction can be reused from the cache.
<br>
If the instruction and its relevant inputs have not changed, Docker reuses the cached layer instead of executing it again.
<br>
However, if an instruction changes or its relevant input files change, Docker rebuilds that layer and the subsequent dependent layers.

---

#### 30. What Is Docker Compose?

Docker Compose is a tool used to define and manage multi-container Docker applications.
<br>
It allows us to configure multiple services, networks, and volumes in a single YAML file, usually named compose.yaml.
<br>
For example, in a Spring Boot application, we can define a Spring Boot service and a MySQL database in the same Compose file.
<br>
Instead of running multiple docker run commands, we can start all the services using a single command:
<br>
docker compose up -d
<br>
Similarly, we can stop and remove the Compose application's containers and networks using:
<br>
docker compose down

---

#### 31. What Is the Difference Between a Dockerfile and a docker-compose.yml File?

A Dockerfile contains instructions to build a Docker image. It defines the base image, application files, dependencies, and startup command.
<br>
On the other hand, a Docker Compose file is used to define and manage multiple services in a single YAML file.

---

#### 32. Can You Use JSON Instead of YAML When Writing a Docker Compose File?

Yes, Docker Compose supports both YAML and JSON formats.
<br>
If we use a JSON file, we can specify it using the -f option.
<br>
For example: docker compose -f compose.json up -d

---

#### 33. How Do You Ensure Container 1 Runs Before Container 2 When Using Docker Compose?

In Docker Compose, we can use the depends_on property to control the startup order of containers.
<br>
For example, if we have a Spring Boot application and a MySQL database, we can make the Spring Boot service depend on the MySQL service.

---

#### 34. How Do You Scale Docker Containers Horizontally?

Horizontal scaling in Docker means increasing the number of container instances running the same application to handle more incoming requests.
<br>
For example, if one Spring Boot container cannot handle the application traffic, we can run multiple instances of that container.
<br>
Docker Compose provides the --scale option to increase the number of replicas.

---

#### 35. What Is the Purpose of the HEALTHCHECK Instruction in a Dockerfile?

The HEALTHCHECK instruction in a Dockerfile is used to monitor the health of a running container.
<br>
It periodically executes a command to check whether the application inside the container is working properly or not.
<br>
For example, in a Spring Boot application, we can use the Spring Boot Actuator health endpoint to check the application's health.
<br>
If the health check succeeds, the container is marked as healthy. If it fails repeatedly, the container is marked as unhealthy.

---

#### 36. How Do You Update a Docker Container Without Losing Data?

To update a Docker container without losing data, we should use Docker volumes or bind mounts for persistent storage.

---

#### 37. Explain the Docker architecture.

Docker follows a client-server architecture. Its main components are Docker Client, Docker Host, and Docker Registry.
<br>
The Docker Client is the interface through which users interact with Docker. It sends requests to the Docker Daemon using the Docker Engine API.
<br>
The Docker Host runs the Docker Daemon, which manages Docker images, containers, networks, and volumes.
<br>
Docker Registry is used to store and distribute Docker images. Docker Hub is a popular example of a Docker Registry.
<br>
For example, when we execute the docker run nginx command, the Docker Client sends a request to the Docker Daemon. The daemon checks whether the Nginx image is available locally. If not, it pulls the image from a registry, creates a container, and starts it.

---

#### 38. What does docker run do internally? Explain the flags -d, --name, -p, -e, -it, --rm.

when we execute the docker run nginx command, the Docker Client sends a request to the Docker Daemon. The daemon checks whether the Nginx image is available locally. If not, it pulls the image from a registry, creates a container, and starts it.
<br>
Docker run provides several useful flags:

1. -d runs the container in detached mode, meaning in the background.
2. --name assigns a custom name to the container.
3. -p maps a host port to a container port.
4. -e sets environment variables inside the container.
5. -it runs the container in interactive mode with a terminal.
6. --rm automatically removes the container when it stops.

---

#### 39. How do you see the logs of a container, and how do you go inside a running container?

We can use the docker logs command to view the logs of a container.
<br>
To enter a running container, we use the docker exec command.

---

#### 40. What is port mapping?

Port mapping in Docker is used to connect a port on the host machine to a port inside a container.
<br>
It allows us to access an application running inside a container from the host machine.
<br>
We use the -p flag to configure port mapping.

---

#### 41. How do you pass configuration to a container?

We can pass configuration to a Docker container using environment variables, environment files and configuration files.
<br>

1. First, we can use the -e flag with the docker run command to pass individual environment variables.
2. Second, we can use the --env-file option to pass multiple environment variables from a file.
3. Third, we can use bind mounts to provide configuration files to the container.

---

#### 42. Why does a container sometimes stop immediately after starting?

A Docker container sometimes stops immediately after starting because its main process has exited or crashed.
<br>
A container remains running as long as its main process is running.
<br>
There can be several reasons for this, such as an application crash, an incorrect ENTRYPOINT or CMD instruction, missing configuration, or insufficient memory.

---

#### 43. RUN vs CMD vs ENTRYPOINT: what is the difference?

RUN, CMD, and ENTRYPOINT are three different instructions used in a Dockerfile.
<br>
RUN executes commands during the image build process. It is commonly used to install packages and dependencies.
<br>
CMD provides the default command or arguments when a container starts. However, it can be overridden by providing a command at runtime.
<br>
ENTRYPOINT defines the main executable that runs when the container starts. Runtime arguments are generally passed to the ENTRYPOINT instead of replacing it.

---

#### 44. Write a Dockerfile for a Spring Boot application and explain each line.

Here is a simple Dockerfile for a Spring Boot application using Java 21.

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Let me explain each instruction.
<br>
First, FROM specifies the base image. Here, we are using Java 21 JRE.
<br>
WORKDIR sets the working directory inside the container to `/app`.
<br>
COPY copies the generated Spring Boot JAR file from the target directory into the container.
<br>
EXPOSE documents that the application listens on port 8080 inside the container.
<br>
Finally, ENTRYPOINT specifies the command that starts the Spring Boot application.
<br>
We can build the image using `docker build -t spring-app:1.0 .` and run the container using `docker run -d -p 8080:8080 spring-app:1.0`.
<br>
This way, we can package and run our Spring Boot application inside a Docker container.

---

#### 45. What is a Docker volume?

A Docker volume is a storage mechanism used to persist data.
<br>
Normally, data stored in a container's writable layer is lost when the container is removed.
<br>
Docker volumes solve this problem by storing data independently of the container.

---

#### 46. What is the Docker network?

A Docker network is a mechanism that allows Docker containers to communicate with each other.

---

#### 47. What is a Docker health check?

A Docker health check is a mechanism used to monitor the health of an application running inside a container.
<br>
It periodically executes a command to check whether the application is working properly or not.
<br>
Docker provides three health statuses: starting, healthy, and unhealthy.

---

#### 48. How do you add a health check to a Spring Boot container?

To add a health check to a Spring Boot container, I use Spring Boot Actuator.
<br>
First, I add the Spring Boot Actuator dependency to my project and expose the health endpoint /actuator/health.
<br>
Next, I add the HEALTHCHECK instruction in the Dockerfile. It periodically sends a request to the health endpoint using curl.
<br>
If the endpoint responds successfully, Docker marks the container as healthy. Otherwise, after the configured number of consecutive failures, Docker marks it as unhealthy.

---

#### 49. What is an image tag?

A Docker image tag is a label used to identify a specific version or variant of a Docker image.
<br>
If we don't specify a tag, Docker uses the latest tag by default.

---

#### 50. How do you push your image to Docker Hub?

First, I log in to Docker Hub using the docker login command.
<br>
Second, I tag my local image with my Docker Hub username, repository name, and version tag using the docker tag command.
<br>
Third, I use the docker push command to upload the image to Docker Hub.

---

#### 51. Your Spring Boot container is running but you cannot open it in the browser. What do you check?

1. First, I would check the container status using docker ps.
2. Second, I would verify the port mapping.
3. Third, I would check the application logs using docker logs to identify any startup errors.

---

#### 52. How would you run your microservices together on one machine?

I would use Docker Compose to run multiple microservices on a single machine.

---

#### 53. In Compose, how do services talk to each other?

In Docker Compose, services communicate with each other through a shared network.
<br>
By default, Docker Compose creates a bridge network and connects all services to it.
<br>
Each service can communicate with another service using its service name instead of its IP address.
