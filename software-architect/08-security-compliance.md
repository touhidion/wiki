# Security & Compliance

## Overview
Essential security practices and compliance requirements for building secure, trustworthy systems.

---

## 1. Security Fundamentals

### CIA Triad
```
┌─────────────────────────────────────┐
│       Confidentiality               │
│   (Data accessible only to          │
│    authorized parties)              │
└────────────┬────────────────────────┘
             │
┌────────────┴────────────────────────┐
│       Integrity                     │
│   (Data accuracy and completeness)  │
└────────────┬────────────────────────┘
             │
┌────────────┴────────────────────────┐
│       Availability                  │
│   (Systems accessible when needed)  │
└─────────────────────────────────────┘
```

### Defense in Depth
```
Multiple layers of security:

┌────────────────────────────┐
│ Physical Security          │
├────────────────────────────┤
│ Network Security (Firewall)│
├────────────────────────────┤
│ Application Security (WAF) │
├────────────────────────────┤
│ Authentication & AuthZ     │
├────────────────────────────┤
│ Data Encryption            │
└────────────────────────────┘

If one layer fails, others protect
```

---

## 2. Authentication & Authorization

### Authentication (Who are you?)

#### Basic Authentication
```http
GET /api/users HTTP/1.1
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=

Base64(username:password)

Pros: Simple
Cons: 
- Credentials sent with every request
- Must use HTTPS
- No logout mechanism
```

#### Session-Based
```
1. User logs in with credentials
2. Server creates session
3. Server returns session ID in cookie
4. Client sends cookie with each request
5. Server validates session

Server-side state required
Traditional web apps
```

#### Token-Based (JWT)
```
1. User logs in
2. Server generates JWT
3. Client stores JWT (localStorage/cookie)
4. Client sends JWT in header
5. Server validates JWT signature

Stateless
Microservices friendly

JWT Structure:
header.payload.signature

{
  "alg": "HS256",
  "typ": "JWT"
}
.
{
  "sub": "user123",
  "name": "John Doe",
  "iat": 1516239022,
  "exp": 1516242622,
  "roles": ["admin", "user"]
}
.
HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
```

#### OAuth 2.0
```
Authorization framework for third-party access

Flow (Authorization Code):

1. User → App: "Login with Google"
2. App → Google: Redirect with client_id
3. User → Google: Login & authorize
4. Google → App: Authorization code
5. App → Google: Exchange code for tokens
6. Google → App: Access token + Refresh token
7. App → Google API: Access token
8. Google API → App: User data

Roles:
- Resource Owner: User
- Client: Your app
- Authorization Server: Google Auth
- Resource Server: Google APIs

Use Cases:
- "Login with Google/Facebook"
- Third-party API access
```

#### OpenID Connect (OIDC)
```
Authentication layer on top of OAuth 2.0

OAuth 2.0: Authorization (what can you access?)
OIDC: Authentication (who are you?)

Returns ID Token (JWT) + Access Token

ID Token:
{
  "iss": "https://accounts.google.com",
  "sub": "123456789",
  "email": "user@example.com",
  "name": "John Doe",
  "picture": "https://..."
}
```

### Authorization (What can you do?)

#### RBAC (Role-Based Access Control)
```
User → Role → Permissions

Roles:
- Admin: Full access
- Manager: Read/Write orders
- User: Read own data

@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(String userId) {
    userRepository.delete(userId);
}

Simple, easy to manage
Good for most applications
```

#### ABAC (Attribute-Based Access Control)
```
Access based on attributes:
- User attributes (department, clearance level)
- Resource attributes (classification, owner)
- Environment attributes (time, location)

Rule:
IF user.department == "Finance" 
   AND resource.type == "Financial Report"
   AND time.hour BETWEEN 9 AND 17
THEN allow READ

More flexible, complex
```

---

## 3. Encryption

### Symmetric Encryption
```
Same key for encrypt and decrypt

AES-256:
Key: 256-bit secret key
Plaintext → Encrypt(key) → Ciphertext
Ciphertext → Decrypt(key) → Plaintext

Fast, efficient
Problem: Key distribution

Use: Data at rest, bulk encryption
```

### Asymmetric Encryption
```
Public key encrypts, private key decrypts

RSA:
Public Key (share freely)
Private Key (keep secret)

Alice encrypts with Bob's public key
Bob decrypts with his private key

Slower than symmetric
Use: Key exchange, digital signatures
```

### Hashing
```
One-way function
Cannot decrypt

Password Storage:
DON'T: Store plaintext passwords
DON'T: Store encrypted passwords (reversible)
DO: Store hashed passwords

bcrypt Example:
password = "secret123"
salt = generateSalt()
hash = bcrypt(password, salt, rounds=12)
store hash in database

Login:
inputPassword = "secret123"
storedHash = getFromDatabase()
valid = bcrypt.compare(inputPassword, storedHash)
```

### TLS/SSL
```
HTTPS = HTTP + TLS

Handshake:
1. Client → Server: Hello, supported ciphers
2. Server → Client: Certificate, public key
3. Client: Validate certificate
4. Client → Server: Encrypted session key (using public key)
5. Both: Use session key for symmetric encryption

Result: Encrypted communication
```

---

## 4. Common Vulnerabilities (OWASP Top 10)

### 1. Injection (SQL Injection)
```sql
-- Vulnerable code
String query = "SELECT * FROM users WHERE username = '" 
    + userInput + "' AND password = '" + password + "'";

-- Attack input
username: admin' OR '1'='1
password: anything

-- Resulting query
SELECT * FROM users WHERE username = 'admin' OR '1'='1' AND password = 'anything'
-- Always true! Bypasses authentication

-- Prevention
PreparedStatement stmt = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ? AND password = ?"
);
stmt.setString(1, username);
stmt.setString(2, password);
```

### 2. Cross-Site Scripting (XSS)
```html
<!-- Vulnerable -->
<div>Welcome, <%= username %></div>

<!-- Attack input -->
username: <script>alert(document.cookie)</script>

<!-- Result -->
<div>Welcome, <script>alert(document.cookie)</script></div>
<!-- Script executes! Steals cookies

<!-- Prevention: Escape output -->
<div>Welcome, <%= escapeHtml(username) %></div>

<!-- Result -->
<div>Welcome, &lt;script&gt;alert(document.cookie)&lt;/script&gt;</div>
<!-- Displayed as text, not executed
```

### 3. Cross-Site Request Forgery (CSRF)
```html
<!-- Attacker's site -->
<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="to" value="attacker" />
  <input type="hidden" name="amount" value="10000" />
</form>
<script>document.forms[0].submit();</script>

<!-- If victim is logged in to bank.com, request succeeds! -->

<!-- Prevention: CSRF Token -->
<form action="/transfer" method="POST">
  <input type="hidden" name="csrf_token" value="{{ csrf_token }}" />
  <input name="to" />
  <input name="amount" />
</form>

Server validates token matches session
```

### 4. Insecure Deserialization
```java
// Vulnerable
ObjectInputStream ois = new ObjectInputStream(inputStream);
User user = (User) ois.readObject(); // Attacker can execute code

// Prevention
// 1. Don't deserialize untrusted data
// 2. Use safe formats (JSON)
// 3. Validate object type
```

### 5. Security Misconfiguration
```
Common mistakes:
- Default credentials (admin/admin)
- Directory listing enabled
- Detailed error messages in production
- Unnecessary services running
- Unpatched systems

Prevention:
✓ Change default credentials
✓ Disable debugging in production
✓ Remove unnecessary features
✓ Regular security updates
✓ Security hardening checklists
```

---

## 5. API Security

### API Authentication
```http
Bearer Token (JWT):
GET /api/users
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

API Key:
GET /api/users
X-API-Key: abc123def456

OAuth 2.0:
GET /api/users
Authorization: Bearer <access_token>
```

### Rate Limiting
```
Prevent abuse and DoS

Strategies:
1. Fixed Window: 100 requests per minute
2. Sliding Window: Rolling 60 seconds
3. Token Bucket: Burst + sustained rate

Response Headers:
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1640000000

HTTP 429: Too Many Requests
```

### Input Validation
```java
@RestController
public class UserController {
    
    @PostMapping("/users")
    public User createUser(@Valid @RequestBody CreateUserRequest request) {
        // Validation happens automatically
    }
}

class CreateUserRequest {
    @NotBlank(message = "Username required")
    @Size(min = 3, max = 20)
    @Pattern(regexp = "^[a-zA-Z0-9_]+$")
    private String username;
    
    @Email
    private String email;
    
    @Min(18)
    @Max(120)
    private Integer age;
}

Always validate:
✓ Type (string, number, etc.)
✓ Format (email, phone, etc.)
✓ Length (min/max)
✓ Range (numeric boundaries)
✓ Allowed characters
✓ Business rules
```

### CORS (Cross-Origin Resource Sharing)
```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsFilter corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(Arrays.asList("https://myapp.com"));
        config.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE"));
        config.setAllowedHeaders(Arrays.asList("*"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return new CorsFilter(source);
    }
}

// Browser sends preflight:
OPTIONS /api/users
Origin: https://myapp.com
Access-Control-Request-Method: POST

// Server responds:
Access-Control-Allow-Origin: https://myapp.com
Access-Control-Allow-Methods: POST, GET, PUT, DELETE
```

---

## 6. Secrets Management

### DON'T Store Secrets in Code
```
❌ Hardcoded in source code
❌ Committed to Git
❌ In configuration files tracked by Git
❌ In environment variables (containers)
```

### DO Use Secret Management
```
AWS Secrets Manager:
{
  "engine": "postgres",
  "host": "db.example.com",
  "username": "admin",
  "password": "secretpassword"
}

# Retrieve in code
import boto3

client = boto3.client('secretsmanager')
secret = client.get_secret_value(SecretId='db-credentials')
credentials = json.loads(secret['SecretString'])

HashiCorp Vault:
$ vault kv put secret/database \
    username=admin \
    password=secretpassword

$ vault kv get secret/database

Azure Key Vault:
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

credential = DefaultAzureCredential()
client = SecretClient(vault_url="https://myvault.vault.azure.net", credential=credential)
secret = client.get_secret("database-password")
```

### Environment-Specific Secrets
```
Development: Different secrets
Staging: Different secrets
Production: Different secrets

Use CI/CD to inject correct secrets
Never share production secrets with developers
```

---

## 7. Security Headers

### Essential Headers
```http
# Prevent XSS
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.com

# Prevent clickjacking
X-Frame-Options: DENY

# Force HTTPS
Strict-Transport-Security: max-age=31536000; includeSubDomains

# Prevent MIME sniffing
X-Content-Type-Options: nosniff

# Referrer policy
Referrer-Policy: no-referrer-when-downgrade

# Permissions policy
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

---

## 8. Compliance & Regulations

### GDPR (General Data Protection Regulation)

#### Key Requirements
```
1. Right to Access: Users can request their data
2. Right to Erasure: Users can delete their data
3. Data Portability: Export data in readable format
4. Consent: Explicit consent for data collection
5. Breach Notification: 72 hours to report breach
6. Data Protection Officer: Required for large orgs
7. Privacy by Design: Security built-in

Penalties: Up to 4% of global revenue or €20 million
```

#### Implementation
```java
@RestController
public class GDPRController {
    
    // Right to access
    @GetMapping("/api/users/{id}/data")
    public UserDataExport exportUserData(@PathVariable Long id) {
        // Return all user data
    }
    
    // Right to erasure
    @DeleteMapping("/api/users/{id}")
    public void deleteUser(@PathVariable Long id) {
        // Anonymize or delete all user data
        userService.gdprDelete(id);
    }
    
    // Consent management
    @PostMapping("/api/consent")
    public void recordConsent(@RequestBody ConsentRequest request) {
        // Record what user consented to
        consentService.record(request);
    }
}
```

### HIPAA (Health Insurance Portability and Accountability Act)
```
Applies to: Healthcare data in US

Requirements:
- Encryption at rest and in transit
- Access controls
- Audit logs
- Backup and disaster recovery
- Business Associate Agreements (BAA)

PHI (Protected Health Information):
- Names, addresses, dates
- Medical records
- Health plan numbers
- Device identifiers

Must be encrypted and access-controlled
```

### PCI-DSS (Payment Card Industry Data Security Standard)
```
Applies to: Credit card processing

12 Requirements:
1. Install firewall
2. Don't use default passwords
3. Protect stored cardholder data
4. Encrypt transmission of data
5. Use antivirus
6. Update systems
7. Restrict access
8. Unique IDs for access
9. Restrict physical access
10. Track and monitor
11. Regular security testing
12. Information security policy

Never store:
- Full magnetic stripe data
- CVV2/CVC2
- PIN

Can store (encrypted):
- PAN (Primary Account Number)
- Cardholder name
- Expiration date
```

### SOC 2 (Service Organization Control)
```
Trust Service Criteria:
1. Security: Protection against unauthorized access
2. Availability: System availability for operation
3. Processing Integrity: Complete, accurate, timely
4. Confidentiality: Confidential information protected
5. Privacy: Personal information handled properly

Types:
- Type I: Point in time assessment
- Type II: 6-12 month period

Required for: SaaS companies, cloud providers
```

---

## 9. Security Best Practices

### Secure Development Lifecycle
```
1. Requirements:
   - Define security requirements
   - Threat modeling
   
2. Design:
   - Security architecture review
   - Choose secure frameworks
   
3. Implementation:
   - Secure coding practices
   - Code review
   - SAST (Static Analysis)
   
4. Testing:
   - Security testing
   - Penetration testing
   - DAST (Dynamic Analysis)
   
5. Deployment:
   - Security configuration
   - Secrets management
   
6. Operations:
   - Monitoring
   - Incident response
   - Patch management
```

### Security Checklist
```
Authentication:
✓ Strong password policy
✓ Multi-factor authentication
✓ Account lockout after failed attempts
✓ Secure password reset flow

Authorization:
✓ Principle of least privilege
✓ Role-based access control
✓ Regular access reviews

Data Protection:
✓ Encryption at rest
✓ Encryption in transit (TLS)
✓ Secure key management
✓ Data classification

Application:
✓ Input validation
✓ Output encoding
✓ Parameterized queries
✓ Security headers
✓ CSRF protection
✓ Rate limiting

Infrastructure:
✓ Firewall configured
✓ Regular patching
✓ Minimal services running
✓ Secure configuration

Monitoring:
✓ Logging enabled
✓ Log aggregation
✓ Anomaly detection
✓ Incident response plan
```

---

## 10. Incident Response

### Process
```
1. Preparation
   - Response plan
   - Team roles
   - Tools ready
   
2. Detection & Analysis
   - Monitor alerts
   - Investigate
   - Determine scope
   
3. Containment
   - Short-term: Isolate affected systems
   - Long-term: Temporary fixes
   
4. Eradication
   - Remove threat
   - Patch vulnerabilities
   
5. Recovery
   - Restore systems
   - Verify security
   - Monitor for reinfection
   
6. Post-Incident
   - Document lessons
   - Update procedures
   - Improve defenses
```

### Example Scenarios

#### Data Breach
```
1. Detect: Unusual database access
2. Contain: Revoke compromised credentials
3. Investigate: Determine what data accessed
4. Notify: Users (GDPR: 72 hours)
5. Fix: Patch vulnerability
6. Monitor: Watch for further attempts
```

#### DDoS Attack
```
1. Detect: Traffic spike
2. Activate: DDoS protection (CloudFlare, AWS Shield)
3. Scale: Auto-scale to handle load
4. Filter: Block malicious IPs
5. Communicate: Inform stakeholders
```

---

## 11. Key Takeaways

### Security Principles
```
1. Least Privilege: Minimum necessary access
2. Defense in Depth: Multiple security layers
3. Fail Securely: Default to secure state
4. Don't Trust Input: Validate everything
5. Keep It Simple: Complexity = vulnerabilities
6. Security by Design: Not an afterthought
```

### Common Mistakes
```
❌ Trusting client-side validation
❌ Rolling your own crypto
❌ Storing passwords in plaintext
❌ Ignoring security updates
❌ Overly permissive CORS
❌ Detailed error messages in production
❌ No rate limiting
❌ Hardcoded secrets
```

### Architect's Responsibilities
```
1. Threat modeling
2. Security requirements
3. Secure architecture design
4. Security reviews
5. Compliance requirements
6. Incident response planning
7. Security training
```

---

## Visualization

```mermaid
graph TD
    A[Security] --> B[Authentication]
    A --> C[Authorization]
    A --> D[Encryption]
    A --> E[Compliance]
    
    B --> F[OAuth/OIDC]
    C --> G[RBAC/ABAC]
    D --> H[TLS/AES]
    E --> I[GDPR/HIPAA/PCI]
    
    F --> J[Secure System]
    G --> J
    H --> J
    I --> J
    
    style A fill:#FFD700
    style J fill:#90EE90
```

**Remember:** Security is not a feature—it's a requirement. Build it in from the start!
