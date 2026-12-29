# MedPharm ERP: Cloud Deployment on AWS with Docker

A medical-domain B2B ERP (React frontend, three Spring Boot microservices, MongoDB Atlas) that I deployed on AWS in two ways: directly on a server with S3 hosting, then fully containerised.

> **Credit:** the application source code is from [shubhamkalsait/medpharm-erp](https://github.com/shubhamkalsait/medpharm-erp). My work is the cloud deployment, containerisation and documentation described here.

## Contents
- [Architecture](#architecture)
- [Tools used and why](#tools-used-and-why)
- [Common setup](#common-setup)
- [Deployment 1: EC2 and S3](#deployment-1-ec2-and-s3)
- [Deployment 2: Docker](#deployment-2-docker)
- [Push images to Docker Hub and ECR](#push-images-to-docker-hub-and-ecr)
- [Troubleshooting](#troubleshooting)
- [Clean up](#clean-up)

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|80| F[frontend: Nginx + React]
    B -->|8081| U[user-service]
    B -->|8082| P[product-service]
    B -->|8083| O[order-service]
    O --> U
    O --> P
    U --> DB[(MongoDB Atlas)]
    P --> DB
    O --> DB
```

## Tools used and why

| Tool | Why |
|---|---|
| React + Vite | User interface |
| Spring Boot, Java 21 | Backend microservices |
| Maven | Builds the `.jar` files |
| MongoDB Atlas | Managed database, one database per service |
| Amazon EC2 | Virtual server |
| Amazon S3 | Static website hosting |
| Docker | Packages each component with what it needs |
| Nginx | Serves the React build in a container |
| Docker Hub, Amazon ECR | Image registries |
| IAM | Permissions for uploading and pushing |

## Common setup

### 1. MongoDB Atlas
1. Create a free cluster (AWS, Mumbai).
2. Create a database user and keep the password private.
3. Create the databases `users_db`, `products_db` and `orders_db`, each with one collection.
4. Copy the cluster host from **Connect → Drivers**.

### 2. EC2 instance
1. Ubuntu Server 24.04 LTS, 4 GB RAM (`c7i-flex.large` used here), 25 GB storage, with a key pair.
2. Security group inbound rules: `22` (SSH), `80` (HTTP), `8081-8083` (backend).
3. In Atlas **Network Access**, add `<EC2-IP>/32`.

### 3. Install tools and get the code
Connect with EC2 Instance Connect, then:
```bash
sudo -i
apt update
apt install git openjdk-21-jdk maven -y
git clone https://github.com/N3i9k3/medpharm-erp.git
cd medpharm-erp
```

### 4. Configure the application
In each service's `src/main/resources/application.yml`, replace `<db_user>`, `<db_password>` and `<cluster-host>` in the `uri:` line:
```bash
vi user-service/src/main/resources/application.yml
vi product-service/src/main/resources/application.yml
vi order-service/src/main/resources/application.yml
```
Put your EC2 public IP in place of `YOUR_EC2_IP`:
```bash
sed -i 's/YOUR_EC2_IP/<EC2-IP>/g' frontend/.env.production
```
Never commit real passwords.

## Deployment 1: EC2 and S3

### 1. Build the backend
```bash
for s in user product order; do
  (cd $s-service && mvn clean package -DskipTests) || break
done
```

### 2. Run the services in the background
```bash
for s in user product order; do
  nohup java -jar $s-service/target/$s-service-*.jar > $s.log 2>&1 &
done
ss -tlnp | grep java
```
`nohup` keeps a service running after the terminal closes. It does not restart it after a reboot.

### 3. Health checks
Each should return `{"status":"UP"}`:
```
http://<EC2-IP>:8081/api/v1/actuator/health
http://<EC2-IP>:8082/api/v1/actuator/health
http://<EC2-IP>:8083/api/v1/actuator/health
```

### 4. Build the frontend
```bash
apt install nodejs npm -y
cd frontend
npm install
npm run build
```

### 5. Create the S3 website
1. Create a bucket and untick **Block all public access**.
2. **Properties → Static website hosting:** enable, with `index.html` as index and error document.
3. **Permissions → Bucket policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::<bucket-name>/*"
  }]
}
```

### 6. Upload
Create an IAM user with S3 access and a CLI access key, then:
```bash
snap install aws-cli --classic
aws configure
aws s3 sync dist/ s3://<bucket-name>/
```
Open the bucket's website endpoint and test.

## Deployment 2: Docker

If Deployment 1 services are running, stop them first to free the ports:
```bash
pkill -f 'service.*\.jar'
```

### 1. Install Docker
```bash
apt install docker.io -y
systemctl start docker     # start now
systemctl enable docker    # start at every boot
```

### 2. Build the jar files
```bash
cd ~/medpharm-erp
for s in user product order; do
  (cd $s-service && mvn clean package -DskipTests) || break
done
```

### 3. The backend Dockerfile
Already in each service folder. Example for `user-service`:
```dockerfile
FROM eclipse-temurin:21-jre-alpine
WORKDIR /opt
COPY target/user-service-1.0.0.jar user-app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "user-app.jar"]
```

### 4. Build and run user and product services
```bash
docker build -t user-service ./user-service
docker build -t product-service ./product-service
docker run -d -p 8081:8081 --name user-app user-service
docker run -d -p 8082:8082 --name product-app product-service
```

### 5. Run the order service
Inside a container, `localhost` means that container, so pass the other containers' IPs:
```bash
docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' user-app product-app
docker build -t order-service ./order-service
docker run -d -p 8083:8083 --name order-app \
  -e USER_SERVICE_URL=http://<user-container-ip>:8081/api/v1 \
  -e PRODUCT_SERVICE_URL=http://<product-container-ip>:8082/api/v1 \
  order-service
```

### 6. Frontend: multistage build
The first stage builds the site with Node; the final image keeps only Nginx and the built files.
```bash
docker build -t frontend ./frontend
docker run -d -p 80:80 --name frontend-app frontend
docker ps
```
Open `http://<EC2-IP>`. You should see four containers running.

## Push images to Docker Hub and ECR

### Docker Hub
Create a **private** repository first.
```bash
docker login -u <dockerhub-user>
for s in user product order; do
  docker tag $s-service <dockerhub-user>/<repo>:$s
  docker push <dockerhub-user>/<repo>:$s
done
docker tag frontend <dockerhub-user>/<repo>:frontend
docker push <dockerhub-user>/<repo>:frontend
docker logout
```

### Amazon ECR
1. Create private repositories: `user-b59`, `product-b59`, `order-b59`, `frontend-b59`.
2. Create an IAM role for EC2 with `AmazonEC2ContainerRegistryPowerUser` and attach it to the instance.
3. Push:
```bash
snap install aws-cli --classic
ECR=<account-id>.dkr.ecr.ap-south-1.amazonaws.com
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin $ECR
for s in user product order; do
  docker tag $s-service $ECR/$s-b59:latest
  docker push $ECR/$s-b59:latest
done
docker tag frontend $ECR/frontend-b59:latest
docker push $ECR/frontend-b59:latest
```

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| `ERR_CONNECTION_REFUSED` on login | `user-service` not running | Restarted services with `nohup` |
| Project folder not found | Logged in as `ubuntu`, not `root` | `sudo -i` |
| AWS CLI install denied | No admin rights | Installed as root |
| `E37: No write since last change` in vi | Unsaved changes | `:wq` to save, `:q!` to discard |
| Build output tracked by Git contained credentials | `target/` was already tracked | Pushed a clean orphan branch without it |
| Git token authentication failed | Token did not paste correctly | Used an SSH deploy key |

## Clean up
Terminate the EC2 instance, then delete unused ECR repositories, S3 bucket, IAM users, keys and roles.

## Security notes and next steps
- Images built this way contain the database credentials. Keep them private, or pass `MONGODB_URI` at runtime.
- The source code has a default admin password and JWT secret. Set `SEED_ADMIN_PASSWORD` and `JWT_SECRET` when deploying.
- Use a Docker network or Docker Compose instead of container IPs.
- Add HTTPS, restrict open ports and automate with CI/CD.
