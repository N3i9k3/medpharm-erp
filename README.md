# MedPharm ERP: Cloud Deployment on AWS with Docker

A medical-domain B2B ERP (React frontend, three Spring Boot microservices, MongoDB Atlas) that I deployed on AWS in two ways: directly on servers, then with containers.

> **Credit:** the application source code is from [shubhamkalsait/medpharm-erp](https://github.com/shubhamkalsait/medpharm-erp). My work is the cloud deployment, containerisation and documentation described here.

## Architecture (Docker deployment)

```mermaid
flowchart LR
    B[Browser] -->|port 80| F[frontend: Nginx + React]
    B -->|8081| U[user-service]
    B -->|8082| P[product-service]
    B -->|8083| O[order-service]
    O --> U
    O --> P
    U --> DB[(MongoDB Atlas)]
    P --> DB
    O --> DB
```

All four containers run on one EC2 instance.

## Tools used and why

| Tool | Why it was used |
|---|---|
| React + Vite | Builds the user interface |
| Spring Boot (Java 21) | Runs the three backend services |
| Maven | Downloads libraries and builds `.jar` files |
| MongoDB Atlas | Managed database, one database per service |
| Amazon EC2 | Virtual server for the application |
| Amazon S3 | Static website hosting (first deployment) |
| Docker | Packages each service with what it needs to run |
| Nginx | Serves the built React files in a container |
| Docker Hub, Amazon ECR | Store the images |
| IAM role | Lets EC2 push to ECR without saved access keys |

## Services

| Service | Port | Database |
|---|---|---|
| user-service | 8081 | `users_db` |
| product-service | 8082 | `products_db` |
| order-service | 8083 | `orders_db` |
| frontend | 80 | none |

Health check for each backend service: `http://<EC2-IP>:<PORT>/api/v1/actuator/health`

## Prerequisites

- AWS account and a MongoDB Atlas cluster
- Ubuntu 24.04 EC2 instance (4 GB RAM used here)
- Security group: 22, 80 and 8081-8083
- EC2 public IP added to the Atlas IP access list

## Configuration

No real credentials are stored in this repository. Before building:

1. In each service's `src/main/resources/application.yml`, replace `<db_user>`, `<db_password>` and `<cluster-host>`.
2. In `frontend/.env.production`, replace `YOUR_EC2_IP`.

## Deployment 1: EC2 and S3

1. Install the tools: `apt install openjdk-21-jdk maven nodejs npm -y`
2. In each service folder: `mvn clean package -DskipTests`
3. Run each service: `nohup java -jar target/<service>-1.0.0.jar > service.log 2>&1 &`
4. In `frontend`: `npm install && npm run build`
5. Create an S3 bucket, enable static website hosting and allow public read.
6. Upload: `aws s3 sync dist/ s3://<bucket-name>/`

## Deployment 2: Docker

### 1. Install Docker

```bash
apt update
apt install docker.io openjdk-21-jdk maven -y
systemctl enable --now docker
```

### 2. Build and run user and product services

```bash
for s in user product; do
  (cd $s-service && mvn clean package -DskipTests && docker build -t $s-service .)
done
docker run -d -p 8081:8081 --name user-app user-service
docker run -d -p 8082:8082 --name product-app product-service
```

### 3. Run the order service

It calls the other two, so pass their container addresses:

```bash
(cd order-service && mvn clean package -DskipTests && docker build -t order-service .)
docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' user-app product-app
docker run -d -p 8083:8083 --name order-app \
  -e USER_SERVICE_URL=http://<user-container-ip>:8081/api/v1 \
  -e PRODUCT_SERVICE_URL=http://<product-container-ip>:8082/api/v1 \
  order-service
```

### 4. Frontend (multistage build)

```bash
docker build -t frontend ./frontend
docker run -d -p 80:80 --name frontend-app frontend
```

### 5. Push to a registry

```bash
# Docker Hub (private repository)
docker login -u <dockerhub-user>
docker tag user-service <dockerhub-user>/<repo>:user
docker push <dockerhub-user>/<repo>:user

# Amazon ECR
ECR=<account-id>.dkr.ecr.<region>.amazonaws.com
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin $ECR
docker tag user-service $ECR/<ecr-repo>:latest
docker push $ECR/<ecr-repo>:latest
```

Repeat the tag and push commands for the other images.

## Problems I solved

| Problem | Cause | Solution |
|---|---|---|
| `ERR_CONNECTION_REFUSED` on login | user-service was not running | Restarted services with `nohup` |
| Project folder not found | Logged in as `ubuntu`, not `root` | Switched with `sudo -i` |
| AWS CLI install denied | No admin rights | Installed as root |

## Limitations and next steps

- Images built with credentials in `application.yml` contain them. Pass `MONGODB_URI` at runtime instead.
- Use a Docker network or Docker Compose instead of container IPs.
- Add HTTPS, change the default admin password and restrict open ports.
- Automate builds and deployment with CI/CD.
