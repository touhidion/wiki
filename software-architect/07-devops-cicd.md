# DevOps & CI/CD

## Overview
DevOps practices and CI/CD pipelines that enable rapid, reliable software delivery.

---

## 1. DevOps Culture & Principles

### Core Concepts
```
Development ←──┬──→ Operations
               │
          Collaboration
               ↓
    Fast, Reliable Delivery

Principles:
1. Collaboration
2. Automation
3. Continuous Improvement
4. Customer-Centric
5. Fail Fast, Learn Faster
```

### The Three Ways

#### 1. Flow (Left to Right)
```
Idea → Code → Build → Test → Deploy → Monitor
       
Optimize the entire pipeline, not individual stages
```

#### 2. Feedback (Right to Left)
```
Production → Monitoring → Alerts → Fix → Deploy

Fast feedback loops at every stage
```

#### 3. Continuous Learning
```
Experimentation
Repetition
Practice
```

---

## 2. Continuous Integration (CI)

### Concept
> Developers integrate code frequently (multiple times per day). Each integration is verified by automated build and tests.

### CI Pipeline
```
Developer commits code
    ↓
Git Repository (GitHub/GitLab)
    ↓
CI Server Triggered (Jenkins/GitHub Actions)
    ↓
┌─────────────────────┐
│ 1. Clone Repository │
├─────────────────────┤
│ 2. Install Depend.  │
├─────────────────────┤
│ 3. Run Linters      │
├─────────────────────┤
│ 4. Run Unit Tests   │
├─────────────────────┤
│ 5. Run Integration  │
├─────────────────────┤
│ 6. Build Artifact   │
├─────────────────────┤
│ 7. Security Scan    │
├─────────────────────┤
│ 8. Store Artifact   │
└─────────────────────┘
    ↓
Notification (Slack/Email)
```

### GitHub Actions Example
```yaml
name: CI Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
    
    - name: Upload artifact
      uses: actions/upload-artifact@v3
      with:
        name: build
        path: dist/
```

### Jenkins Pipeline
```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/repo.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'mvn test'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'mvn verify'
                    }
                }
            }
        }
        
        stage('SonarQube Analysis') {
            steps {
                sh 'mvn sonar:sonar'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp:${BUILD_NUMBER} .'
            }
        }
        
        stage('Push to Registry') {
            steps {
                sh 'docker push myapp:${BUILD_NUMBER}'
            }
        }
    }
    
    post {
        success {
            slackSend(color: 'good', message: "Build Successful: ${env.JOB_NAME} ${env.BUILD_NUMBER}")
        }
        failure {
            slackSend(color: 'danger', message: "Build Failed: ${env.JOB_NAME} ${env.BUILD_NUMBER}")
        }
    }
}
```

### CI Best Practices
```
1. Commit frequently (at least daily)
2. Don't commit broken code
3. Fix broken builds immediately
4. Keep build fast (< 10 minutes)
5. Test in clone of production
6. Make artifacts easily available
7. Everyone can see results
8. Automate deployment
```

---

## 3. Continuous Delivery (CD)

### CD vs CI
```
CI: Code is always in deployable state
CD: Code CAN be deployed to production any time
Continuous Deployment: Code IS deployed automatically

CI → CD → Continuous Deployment
```

### Deployment Pipeline
```
┌──────────────┐
│ Source Code  │
└──────┬───────┘
       ↓
┌──────────────┐
│   CI Build   │
└──────┬───────┘
       ↓
┌──────────────┐
│ Deploy to    │
│ Development  │
└──────┬───────┘
       ↓
┌──────────────┐
│ Deploy to    │
│ Staging      │
└──────┬───────┘
       ↓
┌──────────────┐
│ Run Tests    │
│ - Smoke      │
│ - E2E        │
│ - Performance│
└──────┬───────┘
       ↓ (manual approval)
┌──────────────┐
│ Deploy to    │
│ Production   │
└──────────────┘
```

---

## 4. Deployment Strategies

### Blue-Green Deployment
```
Before:
Users → [Load Balancer] → Blue (v1.0) ✓ Active
                          Green (idle)

Deploy v2.0:
Users → [Load Balancer] → Blue (v1.0)
                          Green (v2.0) ← Deploy here

Switch:
Users → [Load Balancer] → Blue (v1.0) (standby)
                          Green (v2.0) ✓ Active

Rollback: Switch back to Blue instantly

Pros: Zero downtime, instant rollback
Cons: 2x resources, database migrations tricky
```

### Canary Deployment
```
Step 1: Route 5% traffic to v2.0
Users → [LB] → 95% → v1.0
              5%  → v2.0 (monitor closely)

Step 2: If OK, route 25% to v2.0
Users → [LB] → 75% → v1.0
              25% → v2.0

Step 3: Gradually increase to 100%
Users → [LB] → 100% → v2.0

If issues detected: Route traffic back to v1.0

Pros: Gradual rollout, early issue detection
Cons: Complex, requires monitoring
```

### Rolling Deployment
```
Instances: [v1.0] [v1.0] [v1.0] [v1.0]

Step 1:   [v2.0] [v1.0] [v1.0] [v1.0]
Step 2:   [v2.0] [v2.0] [v1.0] [v1.0]
Step 3:   [v2.0] [v2.0] [v2.0] [v1.0]
Step 4:   [v2.0] [v2.0] [v2.0] [v2.0]

Replace instances one at a time

Pros: No additional resources
Cons: Both versions running simultaneously, slower rollout
```

### Feature Flags
```java
@Service
public class OrderService {
    
    @Autowired
    private FeatureFlagService flags;
    
    public void processOrder(Order order) {
        if (flags.isEnabled("new-payment-flow")) {
            // New payment implementation
            newPaymentProcessor.process(order);
        } else {
            // Old payment implementation
            oldPaymentProcessor.process(order);
        }
    }
}

Benefits:
- Deploy code without activating
- A/B testing
- Gradual rollout
- Instant rollback (toggle flag)
- Test in production
```

---

## 5. Infrastructure as Code (IaC)

### Benefits
```
1. Version Control: Track changes
2. Reproducibility: Same result every time
3. Documentation: Code is documentation
4. Testing: Validate before deploy
5. Disaster Recovery: Rebuild quickly
6. Collaboration: Code review infrastructure
```

### Terraform Example
```hcl
# variables.tf
variable "environment" {
  type    = string
  default = "production"
}

# main.tf
resource "aws_instance" "web" {
  count         = var.environment == "production" ? 3 : 1
  ami           = "ami-12345678"
  instance_type = "t3.medium"
  
  tags = {
    Name        = "web-server-${count.index}"
    Environment = var.environment
  }
}

resource "aws_lb" "main" {
  name               = "web-lb"
  load_balancer_type = "application"
  subnets            = var.subnet_ids
}

resource "aws_lb_target_group" "web" {
  name     = "web-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = var.vpc_id
  
  health_check {
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 2
  }
}

# Attach instances to load balancer
resource "aws_lb_target_group_attachment" "web" {
  count            = length(aws_instance.web)
  target_group_arn = aws_lb_target_group.web.arn
  target_id        = aws_instance.web[count.index].id
  port             = 80
}
```

### Ansible (Configuration Management)
```yaml
# playbook.yml
---
- name: Configure Web Servers
  hosts: webservers
  become: yes
  
  vars:
    app_port: 8080
    app_version: "1.2.0"
  
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
    
    - name: Install Docker
      apt:
        name: docker.io
        state: present
    
    - name: Pull application image
      docker_image:
        name: "myapp:{{ app_version }}"
        source: pull
    
    - name: Start application container
      docker_container:
        name: myapp
        image: "myapp:{{ app_version }}"
        state: started
        ports:
          - "{{ app_port }}:8080"
        restart_policy: always
    
    - name: Configure nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/myapp
      notify: Restart nginx
  
  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

---

## 6. Monitoring & Observability

### Three Pillars

#### 1. Metrics
```
System Metrics:
- CPU usage
- Memory usage
- Disk I/O
- Network traffic

Application Metrics:
- Request rate
- Response time
- Error rate
- Throughput

Business Metrics:
- Orders per minute
- Revenue
- Active users
- Conversion rate

Tools: Prometheus, Datadog, CloudWatch
```

#### 2. Logs
```
Log Levels:
ERROR: Something failed
WARN:  Potential issue
INFO:  Informational
DEBUG: Detailed debugging

Structured Logging (JSON):
{
  "timestamp": "2026-01-20T10:30:00Z",
  "level": "ERROR",
  "service": "order-service",
  "traceId": "abc-123",
  "message": "Payment failed",
  "userId": "user-456",
  "orderId": "order-789",
  "error": "Insufficient funds"
}

Tools: ELK Stack, Splunk, CloudWatch Logs
```

#### 3. Traces
```
Distributed Tracing:

Request comes in
    ↓
API Gateway (10ms)
    ↓
Auth Service (5ms)
    ↓
Order Service (50ms)
    ├→ Inventory Service (20ms)
    ├→ Payment Service (100ms) ← Bottleneck!
    └→ Notification Service (5ms)
    
Total: 190ms

See entire request journey across services

Tools: Jaeger, Zipkin, AWS X-Ray
```

### Prometheus & Grafana
```yaml
# Prometheus config
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'web-app'
    static_configs:
      - targets: ['localhost:8080']
  
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']
```

```java
// Application metrics
@RestController
public class MetricsController {
    
    private final Counter requestCounter;
    private final Timer requestTimer;
    
    public MetricsController(MeterRegistry registry) {
        this.requestCounter = Counter.builder("api_requests_total")
            .description("Total API requests")
            .tag("endpoint", "/api/users")
            .register(registry);
            
        this.requestTimer = Timer.builder("api_request_duration")
            .description("API request duration")
            .register(registry);
    }
    
    @GetMapping("/api/users")
    public List<User> getUsers() {
        requestCounter.increment();
        return requestTimer.record(() -> {
            return userService.getAllUsers();
        });
    }
}
```

### Alerting
```yaml
# Alertmanager rules
groups:
  - name: application
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status="500"}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} for {{ $labels.instance }}"
      
      - alert: HighResponseTime
        expr: http_request_duration_seconds > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High response time"
```

---

## 7. Testing in CI/CD

### Testing Pyramid
```
        ╱ ╲
       ╱ E2E╲      ← Few, slow, expensive
      ╱─────╲
     ╱ Integ╲      ← Moderate
    ╱────────╲
   ╱  Unit    ╲    ← Many, fast, cheap
  ╱____________╲

Unit Tests:
- Test individual functions/methods
- Fast (milliseconds)
- 70-80% of tests

Integration Tests:
- Test component interactions
- Moderate speed (seconds)
- 15-20% of tests

E2E Tests:
- Test entire user flows
- Slow (minutes)
- 5-10% of tests
```

### Test Automation
```java
// Unit Test
@Test
public void testCalculateTotal() {
    Order order = new Order();
    order.addItem(new Item("Product", 10.0, 2));
    
    assertEquals(20.0, order.calculateTotal());
}

// Integration Test
@SpringBootTest
@AutoConfigureMockMvc
public class OrderControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    public void testCreateOrder() throws Exception {
        mockMvc.perform(post("/api/orders")
            .contentType(MediaType.APPLICATION_JSON)
            .content("{\"userId\": 1, \"items\": [...]}"))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").exists());
    }
}

// E2E Test (Selenium)
@Test
public void testCheckoutFlow() {
    driver.get("http://localhost:3000");
    driver.findElement(By.id("add-to-cart")).click();
    driver.findElement(By.id("checkout")).click();
    driver.findElement(By.id("payment-submit")).click();
    
    WebElement confirmation = driver.findElement(By.id("order-confirmation"));
    assertTrue(confirmation.isDisplayed());
}
```

---

## 8. Security in DevOps (DevSecOps)

### Shift Left Security
```
Traditional:     Dev → QA → Security → Deploy
DevSecOps:       Dev+Security → QA+Security → Deploy

Integrate security early and throughout
```

### Security Practices

#### 1. Dependency Scanning
```yaml
# GitHub Actions
- name: Run Snyk to check for vulnerabilities
  uses: snyk/actions/node@master
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

Tools: Snyk, OWASP Dependency Check, npm audit
```

#### 2. SAST (Static Analysis)
```yaml
# SonarQube in pipeline
- name: SonarQube Scan
  run: |
    sonar-scanner \
      -Dsonar.projectKey=myapp \
      -Dsonar.sources=src \
      -Dsonar.host.url=${{ secrets.SONAR_HOST }} \
      -Dsonar.login=${{ secrets.SONAR_TOKEN }}

Checks: SQL injection, XSS, hardcoded secrets
```

#### 3. Container Scanning
```yaml
# Trivy scan
- name: Scan Docker image
  run: |
    trivy image --severity HIGH,CRITICAL myapp:latest
```

#### 4. Secrets Management
```
DON'T: Commit secrets to Git
DO: Use secrets management

GitHub Secrets:
${{ secrets.DATABASE_PASSWORD }}

AWS Secrets Manager:
aws secretsmanager get-secret-value --secret-id db-password

HashiCorp Vault:
vault kv get -field=password secret/database
```

---

## 9. GitOps

### Concept
```
Git as single source of truth for infrastructure

Developer commits code
    ↓
Git Repository (Desired State)
    ↓
GitOps Operator (ArgoCD/Flux)
    ↓
Compare with Cluster (Actual State)
    ↓
Apply changes automatically
```

### ArgoCD Example
```yaml
# application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/user/repo
    targetRevision: main
    path: k8s/
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true      # Delete removed resources
      selfHeal: true   # Sync if manual changes made
```

---

## 10. Key Takeaways

### DevOps Principles
```
1. Automation is key
2. Fast feedback loops
3. Continuous improvement
4. Blameless culture
5. Everything as code
6. Monitor everything
```

### CI/CD Checklist
```
✓ Automated builds
✓ Automated tests (unit, integration, E2E)
✓ Code quality gates
✓ Security scanning
✓ Automated deployments
✓ Rollback capability
✓ Monitoring & alerting
✓ Infrastructure as Code
✓ Configuration management
✓ Secrets management
```

### Common Pitfalls
```
❌ Long build times (>30 min)
❌ Flaky tests
❌ Manual deployment steps
❌ No rollback plan
❌ Insufficient monitoring
❌ Deploying on Fridays
❌ No staging environment
❌ Ignoring failed builds
```

---

## Visualization

```mermaid
graph LR
    A[Code] --> B[Build]
    B --> C[Test]
    C --> D[Deploy Dev]
    D --> E[Deploy Staging]
    E --> F{Approval}
    F -->|Yes| G[Deploy Prod]
    F -->|No| H[Rollback]
    G --> I[Monitor]
    I -->|Issues| H
    
    style A fill:#FFD700
    style G fill:#90EE90
    style H fill:#FF6B6B
```

**Remember:** DevOps is not a tool or role—it's a culture of collaboration and continuous improvement!
