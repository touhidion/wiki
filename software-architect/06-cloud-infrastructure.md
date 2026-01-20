# Cloud & Infrastructure

## Overview
Modern cloud platforms, containerization, and infrastructure management essential for scalable applications.

---

## 1. Cloud Service Models

### IaaS, PaaS, SaaS Comparison

```
┌──────────────────────────────────────────────┐
│ On-Premises  │ IaaS    │ PaaS    │ SaaS     │
├──────────────────────────────────────────────┤
│ Applications │ You     │ You     │ Vendor   │
│ Data         │ You     │ You     │ Vendor   │
│ Runtime      │ You     │ Vendor  │ Vendor   │
│ Middleware   │ You     │ Vendor  │ Vendor   │
│ OS           │ You     │ Vendor  │ Vendor   │
│ Virtualizat  │ You     │ Vendor  │ Vendor   │
│ Servers      │ You     │ Vendor  │ Vendor   │
│ Storage      │ You     │ Vendor  │ Vendor   │
│ Networking   │ You     │ Vendor  │ Vendor   │
└──────────────────────────────────────────────┘

IaaS (Infrastructure as a Service):
- EC2, Azure VMs, Google Compute Engine
- You manage: OS, middleware, apps
- Vendor manages: Hardware, networking

PaaS (Platform as a Service):
- Elastic Beanstalk, Azure App Service, Google App Engine
- You manage: Apps, data
- Vendor manages: Everything else

SaaS (Software as a Service):
- Gmail, Salesforce, Office 365
- You manage: Data, access
- Vendor manages: Everything
```

### When to Use Each
```
IaaS:
✓ Need full control over OS
✓ Legacy applications
✓ Custom networking requirements

PaaS:
✓ Focus on development, not infrastructure
✓ Faster deployment
✓ Auto-scaling needed

SaaS:
✓ Standard functionality
✓ No development needed
✓ Quick implementation
```

---

## 2. AWS Core Services

### Compute

#### EC2 (Elastic Compute Cloud)
```
Virtual machines in the cloud

Instance Types:
- t3: General purpose, burstable
- m5: Balanced compute/memory
- c5: Compute optimized
- r5: Memory optimized
- p3: GPU instances

Pricing:
- On-Demand: Pay by hour
- Reserved: 1-3 year commitment (discount)
- Spot: Bid for unused capacity (cheap, can be terminated)
```

#### Lambda (Serverless)
```
Run code without managing servers

Characteristics:
- Event-driven
- Auto-scaling
- Pay per execution
- Max 15 minutes execution

Use Cases:
- Image processing
- Data transformation
- API backends
- Scheduled tasks

Example:
def lambda_handler(event, context):
    # Process S3 upload event
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    # Process file
    return {'statusCode': 200}
```

#### ECS/EKS (Container Services)
```
ECS (Elastic Container Service):
- AWS-native container orchestration
- Simpler than Kubernetes
- Tight AWS integration

EKS (Elastic Kubernetes Service):
- Managed Kubernetes
- Portable across clouds
- More complex, more flexible
```

### Storage

#### S3 (Simple Storage Service)
```
Object storage

Storage Classes:
┌────────────────┬──────────┬─────────┬──────────┐
│ Class          │ Cost     │ Speed   │ Use Case │
├────────────────┼──────────┼─────────┼──────────┤
│ Standard       │ $$$$     │ Fast    │ Active   │
│ Intelligent-T  │ Auto     │ Fast    │ Unknown  │
│ Infrequent Acc │ $$       │ Fast    │ Backup   │
│ Glacier        │ $        │ Slow    │ Archive  │
│ Glacier Deep   │ ¢        │ V.Slow  │ Complian │
└────────────────┴──────────┴─────────┴──────────┘

Features:
- Versioning
- Encryption
- Lifecycle policies
- Static website hosting
- Event notifications
```

#### EBS (Elastic Block Store)
```
Block storage for EC2

Volume Types:
- gp3/gp2: SSD, general purpose
- io2: High performance SSD
- st1: HDD, throughput optimized
- sc1: HDD, cold storage

Use: Database storage, file systems
```

### Database

#### RDS (Relational Database Service)
```
Managed databases:
- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server

Features:
- Automated backups
- Multi-AZ (high availability)
- Read replicas
- Automated patching
```

#### DynamoDB
```
NoSQL key-value database

Characteristics:
- Fully managed
- Millisecond latency
- Auto-scaling
- Event streams

Data Model:
{
  "UserId": "123",           // Partition key
  "OrderId": "order-456",    // Sort key
  "Total": 99.99,
  "Items": [...]
}
```

### Networking

#### VPC (Virtual Private Cloud)
```
Isolated network in AWS

Components:
┌─────────────────────────────────┐
│           VPC (10.0.0.0/16)     │
│  ┌──────────────────────────┐   │
│  │ Public Subnet            │   │
│  │ 10.0.1.0/24              │   │
│  │ [NAT] [Load Balancer]    │   │
│  └──────────────────────────┘   │
│  ┌──────────────────────────┐   │
│  │ Private Subnet           │   │
│  │ 10.0.2.0/24              │   │
│  │ [App Servers] [DB]       │   │
│  └──────────────────────────┘   │
└─────────────────────────────────┘

Internet Gateway: Public internet access
NAT Gateway: Private subnets internet access
Security Groups: Virtual firewalls
```

#### Route 53 (DNS)
```
DNS and domain registration

Routing Policies:
- Simple: One resource
- Weighted: Traffic distribution
- Latency: Lowest latency endpoint
- Failover: Primary/secondary
- Geolocation: By user location
```

---

## 3. Azure Core Services

### Compute

#### Virtual Machines
```
Similar to EC2

Series:
- B: Burstable
- D: General purpose
- F: Compute optimized
- E: Memory optimized
- N: GPU

Availability Sets: 99.95% SLA
Availability Zones: 99.99% SLA
```

#### Azure Functions
```
Serverless (like Lambda)

Triggers:
- HTTP
- Timer
- Queue
- Blob storage
- Event Grid

[FunctionName("ProcessOrder")]
public static void Run(
    [QueueTrigger("orders")] string orderMsg,
    ILogger log)
{
    // Process order
}
```

#### AKS (Azure Kubernetes Service)
```
Managed Kubernetes

Features:
- Azure AD integration
- Azure Monitor integration
- Virtual nodes (serverless containers)
- Dev Spaces
```

### Storage

#### Blob Storage
```
Object storage (like S3)

Tiers:
- Hot: Frequent access
- Cool: Infrequent (30+ days)
- Archive: Rare (180+ days)

Types:
- Block blobs: Files, images
- Append blobs: Logs
- Page blobs: Virtual machine disks
```

### Database

#### Azure SQL Database
```
Managed SQL Server

Purchasing Models:
- DTU: Database Transaction Units (simple)
- vCore: Virtual cores (flexible)

Features:
- Auto-tuning
- Threat detection
- Geo-replication
```

#### Cosmos DB
```
Multi-model NoSQL database

APIs:
- SQL (Document)
- MongoDB
- Cassandra
- Gremlin (Graph)
- Table

Global Distribution:
- Multi-region writes
- 5 consistency levels
- < 10ms latency
```

---

## 4. Google Cloud Platform (GCP)

### Core Services

```
Compute:
- Compute Engine (VMs)
- Cloud Functions (Serverless)
- Cloud Run (Containers)
- GKE (Kubernetes)

Storage:
- Cloud Storage (Object)
- Persistent Disk (Block)

Database:
- Cloud SQL (Relational)
- Cloud Spanner (Global SQL)
- Firestore (NoSQL)
- Bigtable (Wide-column)

Networking:
- Cloud Load Balancing
- Cloud CDN
- Cloud VPN
```

### Unique Features
```
BigQuery: Serverless data warehouse
- SQL queries on petabytes
- Pay per query
- ML built-in

Cloud Pub/Sub: Messaging
- Global message queue
- At-least-once delivery
- Push/pull subscriptions
```

---

## 5. Docker & Containerization

### Docker Basics

#### Dockerfile
```dockerfile
# Base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Set user (security)
USER node

# Start application
CMD ["node", "server.js"]
```

#### Multi-Stage Build
```dockerfile
# Build stage
FROM maven:3.8-openjdk-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Runtime stage
FROM openjdk:17-jre-slim
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]

# Result: Smaller image (no build tools)
```

### Docker Compose
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgres://db/myapp
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=secret
  
  redis:
    image: redis:7-alpine
    
volumes:
  pgdata:
```

### Docker Best Practices
```
1. Use official base images
2. Multi-stage builds for smaller images
3. .dockerignore file (like .gitignore)
4. Run as non-root user
5. One process per container
6. Use specific tags (not :latest)
7. Layer caching optimization
8. Health checks

.dockerignore:
node_modules
.git
.env
*.md
tests/
```

---

## 6. Kubernetes (K8s)

### Core Concepts

#### Architecture
```
┌──────────────────────────────────────┐
│         Control Plane                │
│  ┌─────────┐  ┌──────────────────┐  │
│  │API      │  │ Scheduler        │  │
│  │Server   │  │ Controller       │  │
│  └─────────┘  │ etcd (state)     │  │
│               └──────────────────┘  │
└──────────────────┬───────────────────┘
                   │
    ┌──────────────┴──────────────┐
    │                             │
┌───▼──────┐  ┌───────────┐  ┌───▼──────┐
│  Node 1  │  │  Node 2   │  │  Node 3  │
│          │  │           │  │          │
│ [Kubelet]│  │ [Kubelet] │  │ [Kubelet]│
│ [Pods]   │  │ [Pods]    │  │ [Pods]   │
└──────────┘  └───────────┘  └──────────┘
```

#### Pod
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:1.21
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

#### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: myapp:1.0.0
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
```

#### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
    
# Types:
# ClusterIP: Internal only (default)
# NodePort: External access via node IP
# LoadBalancer: Cloud load balancer
# ExternalName: DNS alias
```

#### ConfigMap & Secret
```yaml
# ConfigMap (non-sensitive)
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"

---
# Secret (sensitive)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # base64 encoded

---
# Usage in Pod
spec:
  containers:
  - name: app
    env:
    - name: APP_ENV
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_ENV
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

#### Ingress
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

### Helm (Package Manager)
```yaml
# Chart structure
mychart/
  Chart.yaml         # Chart metadata
  values.yaml        # Default values
  templates/         # K8s manifests
    deployment.yaml
    service.yaml
    ingress.yaml

# Install chart
helm install my-release ./mychart

# With custom values
helm install my-release ./mychart \
  --set replicaCount=5 \
  --set image.tag=2.0.0
```

---

## 7. Infrastructure as Code (IaC)

### Terraform

#### Basic Structure
```hcl
# Provider configuration
provider "aws" {
  region = "us-east-1"
}

# Resource: EC2 instance
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  
  tags = {
    Name = "WebServer"
    Environment = "Production"
  }
}

# Output
output "instance_ip" {
  value = aws_instance.web.public_ip
}

# Commands
terraform init      # Initialize
terraform plan      # Preview changes
terraform apply     # Apply changes
terraform destroy   # Tear down
```

#### Modules
```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = var.public_subnet_cidr
}

# Root main.tf
module "vpc" {
  source             = "./modules/vpc"
  vpc_cidr          = "10.0.0.0/16"
  public_subnet_cidr = "10.0.1.0/24"
}
```

### CloudFormation (AWS)
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Simple EC2 instance'

Parameters:
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues:
      - t3.micro
      - t3.small

Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-12345678
      InstanceType: !Ref InstanceType
      Tags:
        - Key: Name
          Value: WebServer

Outputs:
  PublicIP:
    Value: !GetAtt WebServer.PublicIp
```

---

## 8. Cloud Design Patterns

### Multi-Cloud Strategy
```
Benefits:
+ Avoid vendor lock-in
+ Best services from each cloud
+ Geographic coverage
+ Resilience

Challenges:
- Increased complexity
- Different APIs/tools
- Data transfer costs
- Skills required
```

### Cloud-Native Principles
```
1. Microservices architecture
2. Containerization
3. Dynamic orchestration (K8s)
4. API-based communication
5. Stateless applications
6. Infrastructure as Code
7. Automated CI/CD
8. Observability built-in
```

### Cost Optimization
```
Strategies:
1. Right-sizing: Match resources to needs
2. Reserved instances: Long-term commitment
3. Spot instances: Non-critical workloads
4. Auto-scaling: Scale down when idle
5. Lifecycle policies: Move old data to cheap storage
6. Delete unused resources
7. Use PaaS/Serverless when appropriate
8. Monitor and analyze costs

Tools:
- AWS Cost Explorer
- Azure Cost Management
- GCP Cost Management
```

---

## 9. Key Takeaways

### Choosing Cloud Provider
```
AWS:
✓ Most services
✓ Largest market share
✓ Best for startups

Azure:
✓ Microsoft integration
✓ Hybrid cloud
✓ Enterprise focus

GCP:
✓ Data/ML services
✓ Kubernetes (origin)
✓ Developer-friendly

Multi-Cloud:
✓ Best of breed
✓ Vendor independence
⚠ Complex management
```

### Containerization Benefits
```
1. Consistency (dev = prod)
2. Portability
3. Efficient resource use
4. Fast deployment
5. Easy scaling
6. Microservices enabler
```

### IaC Benefits
```
1. Version control
2. Reproducible
3. Documentation as code
4. Peer review
5. Automated testing
6. Disaster recovery
```

---

## Visualization

```mermaid
graph TD
    A[Cloud Infrastructure] --> B[Compute]
    A --> C[Storage]
    A --> D[Database]
    A --> E[Networking]
    
    B --> F[Containers]
    F --> G[Kubernetes]
    
    H[IaC] --> I[Terraform]
    H --> J[CloudFormation]
    
    G --> K[Production System]
    I --> K
    
    style A fill:#FFD700
    style K fill:#90EE90
```

**Remember:** Cloud is not just servers—it's a complete platform for building modern, scalable applications!
