# Order Service

## Lab 7: Docker

### Running Order in Docker

```
.\mvnw.cmd clean package
docker build -t cicd1-order-service:lab7 .
docker run -d --name order-lab7 -p 8082:8082 cicd1-order-service:lab7
```

Swagger: http://localhost:8082/swagger-ui/index.html

### Docker images

![Catalog and Order Docker images](images/docker-images.png)

Catalog product retrieved after `docker compose down` and `docker compose up -d`: ID 1, Keyboard

### Questions

**1. Why must Maven package run before docker build with the Dockerfile used here?**

The Dockerfile only copies the finished JAR from the target folder, it doesn't compile the code. If Maven hasn't run, there is no JAR to copy and the build fails.

**2. What is the difference between an image and a running container?**

An image is the saved package with Java and the app inside it. A container is a running copy of that image, and I can start more than one from the same image.

**3. What does 8082:8082 mean? Does EXPOSE 8082 alone make the application accessible from Windows?**

The first 8082 is the port on my PC and the second is the port inside the container. EXPOSE on its own only documents the port, so I still need -p to open it from Windows.

**4. Why might a Feign request to localhost:8081 fail when Order is running in its own container?**

Inside the container, localhost means the Order container itself, not my PC or the Catalog container. Nothing is running on port 8081 there, so the connection is refused.

**5. Why did the Catalog Product survive after docker compose down and up -d? What would happen with an in-memory H2 database?**

The database file is stored in the catalog_data volume, and docker compose down doesn't delete volumes. The new container opened the same file. With an in-memory database the product would be lost when the container stopped.
