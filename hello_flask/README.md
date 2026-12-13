# Flask & MySQL Containerization with Docker and AWS ECR

## Project Overview

This project demonstrates the containerization of a Flask
application and MySQL database using Docker, with AWS
Elastic Container Registry (ECR) for application image
storage and Docker Compose for multi-container orchestration.

The deployment demonstrates container networking,
service discovery, environment variable configuration,
image management and application verification.

## Architecture

![Docker Architecture](architecture/docker-flask-mysql-architecture.png)

The architecture consists of:

- A Flask application image stored in AWS ECR.
- A MySQL 8 image pulled from Docker Hub.
- Two containers orchestrated using Docker Compose.
- A shared Docker bridge network for internal communication.
- Docker DNS for service discovery using the `mydb` hostname.
- Host port 5002 mapped to container port 5002 for HTTP access.

Container IP addresses shown in the diagram are dynamically
assigned and may change when containers are recreated.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Python / Flask | Web application |
| MySQL 8 | Database service |
| AWS ECR | Private container image registry |
| Docker Hub | Public container image registry |
| AWS CLI | ECR authentication |
| Docker Bridge Network | Internal container communication |
| Git & GitHub | Version control and project documentation |


## Repository Structure

```text
hello_flask/
├── architecture/
│   ├── docker-flask-mysql-architecture.drawio
│   └── docker-flask-mysql-architecture.png
├── screenshots/
│   ├── 01-docker-image-build.png
│   ├── 02-docker-image-tagging.png
│   ├── 03-ecr-authentication.png
│   ├── 04-ecr-image-push.png
│   ├── 05-ecr-repository.png
│   ├── 06-compose-deployment.png
│   ├── 07-running-containers.png
│   ├── 08-docker-network.png
│   └── 09-application-verification.png
├── .dockerignore
├── .env.example
├── .gitignore
├── app.py
├── docker-compose.yml
├── Dockerfile
└── README.md
```

The `.env` file is excluded from version control to prevent
database credentials from being exposed. The `.env.example`
file provides a template for local environment configuration.


## Application Containerization

The Flask application is packaged into a Docker image
using a Dockerfile.

The Dockerfile performs the following operations:

- Uses a lightweight Python base image.
- Sets the working directory to `/app`.
- Copies the application files into the image.
- Installs system and Python dependencies.
- Exposes application port 5002.
- Defines the command used to start the Flask application.

### Building the Image

```bash
docker build -t flask-mysql:v2 .
```

The `v2` tag identifies the updated application image,
which uses environment variables instead of hardcoded
database credentials.

![Docker Image Build](screenshots/01-docker-image-build.png)

## AWS ECR Integration

AWS Elastic Container Registry (ECR) is used as a private
container registry to store and distribute the Flask
application image.

### Image Tagging

The locally built image was tagged with the ECR repository
URI before being pushed to the registry.

![Image Tagging](screenshots/02-docker-image-tagging.png)

### Registry Authentication

The AWS CLI was used to authenticate Docker with ECR.
A dedicated IAM user with ECR permissions was configured
to manage container images.

![ECR Authentication](screenshots/03-ecr-authentication.png)

### Pushing the Image

The tagged application image was pushed to the private
ECR repository.

![Image Push](screenshots/04-ecr-image-push.png)

### Repository Verification

The AWS Management Console was used to verify that the
`flask-mysql:v2` image was successfully stored in ECR
within the `eu-north-1` region.

![ECR Repository](screenshots/05-ecr-repository.png)

Storing the image in a remote registry allows the
application to be deployed without rebuilding the image
on each deployment.

## Docker Compose Deployment

Docker Compose is used to define and manage the Flask
application and MySQL database as a multi-container deployment.

The Compose configuration defines two services:

- `web`: Pulls the prebuilt Flask application image from AWS ECR.
- `mydb`: Uses the MySQL 8 image from Docker Hub.

Both services receive database credentials through environment
variables, avoiding hardcoded passwords in the application code
and Compose configuration.

### Environment Configuration

Create a local environment file using the provided template:

```bash
cp .env.example .env
```

Update the `.env` file with your database password before deployment.

### Starting the Deployment

After authenticating with AWS ECR, start the services:

```bash
docker compose up -d
```

![Docker Compose Deployment](screenshots/06-compose-deployment.png)

Unlike the initial image build, the final deployment uses
the prebuilt application image stored in AWS ECR rather
than building it locally from the Dockerfile.

### Verifying Running Containers

```bash
docker ps
```

![Running Containers](screenshots/07-running-containers.png)

## Networking and Service Communication

Docker Compose automatically creates a shared bridge
network named `hello_flask_default`, allowing the Flask
and MySQL containers to communicate internally.

### Service Discovery

Docker's internal DNS resolves the service name `mydb`
to the MySQL container's IP address.

This allows the Flask application to connect to the
database without relying on a hardcoded IP address.

### Port Configuration

| Port | Purpose |
|------|---------|
| 5002:5002 | Host-to-container HTTP access |
| 3306 | Internal MySQL communication |

The MySQL port is not published to the host, as database
access is only required by the Flask container.

### Network Verification

The following command was used to inspect the network
and verify that both containers were connected:

```bash
docker network inspect hello_flask_default
```

![Docker Network](screenshots/08-docker-network.png)

Using service names rather than static IP addresses
allows containers to be recreated without requiring
changes to the application configuration.

## Deployment Verification

The application was tested from the local Docker host
to verify HTTP accessibility and successful communication
between the Flask and MySQL containers.

### Application Testing

```bash
curl -i http://localhost:5002
```

The application returned an HTTP 200 OK response with
the following output:

```text
Hello, World! MySQL version: 8.4.13
```

![Application Verification](screenshots/09-application-verification.png)

### Verification Results

| Component | Result |
|-----------|--------|
| Flask container | Running |
| MySQL container | Running |
| HTTP connectivity | Successful |
| Internal DNS resolution | Successful |
| Database authentication | Successful |
| Database query | Successful |

The successful response confirms end-to-end communication
between the client, Flask application and MySQL database.

## Troubleshooting

Several issues were encountered during the initial build
and deployment process.

### Missing Build Dependencies

**Issue:** The Docker image build failed while installing
the `mysqlclient` Python package.

**Cause:** Required system-level build dependencies were missing.

**Resolution:** Installed the required dependencies, including
`pkg-config`, through the Dockerfile before installing
the Python packages.

### Port Conflict

**Issue:** Docker Compose could not start the Flask container
because the required host port was already in use.

**Cause:** A previously created container was still running
and occupying the port.

**Resolution:** Identified the conflicting container using
`docker ps` and stopped it before restarting the deployment.

### Database Connectivity

**Issue:** The Flask application could not resolve the
MySQL hostname.

**Cause:** The database service name in Docker Compose did
not match the hostname configured in the application.

**Resolution:** Updated the Compose service name to `mydb`,
allowing Docker's internal DNS to resolve the correct container.

### Environment Variable Configuration

**Issue:** Docker Compose reported that the database
password variable was not set.

**Cause:** The local `.env` file had not been populated.

**Resolution:** Configured and saved the required environment
variable before validating and restarting the deployment.


## Security Considerations

The following measures were implemented to improve
security and credential management:

- Removed hardcoded database passwords from the application.
- Used environment variables to supply database credentials.
- Excluded the `.env` file from Git using `.gitignore`.
- Excluded sensitive configuration files from the Docker
  build context using `.dockerignore`.
- Used a dedicated IAM user for AWS ECR access.
- Stored the application image in a private ECR repository.
- Kept the MySQL port unpublished to the host.

## Future Improvements

This project is a local containerization lab rather than
a production deployment. Potential improvements include:

- Implementing container health checks.
- Configuring persistent database storage using named volumes.
- Creating a dedicated MySQL user with restricted permissions.
- Upgrading to a supported Python base image.
- Using a dedicated secrets management solution.
- Automating image builds and registry pushes through CI/CD.
- Deploying the containerized application using AWS ECS.
- Implementing container monitoring and centralized logging.

## Conclusion

This project demonstrates the complete container image
lifecycle, from local image creation and remote registry
storage to multi-container deployment and verification.

It also demonstrates practical experience with Docker
networking, service discovery, credential management
and systematic troubleshooting.
