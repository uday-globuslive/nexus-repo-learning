# Common Use Cases and Implementation Patterns

## Use Case 1: Software Development Company

### **Scenario**: 
Mid-size software company with 50 developers, multiple teams building web applications using Java (Spring Boot), JavaScript (React), and Python (Django).

### **Requirements**:
- Fast build times for developers
- Secure storage of proprietary libraries  
- Control over external dependencies
- Support for multiple technology stacks
- CI/CD pipeline integration

### **Implementation**:

#### **Repository Architecture**:
```
Technology Stack Repositories:

Java/Maven:
├── maven-proxy-central        → Maven Central cache
├── maven-proxy-spring         → Spring repository cache  
├── maven-hosted-company       → Private Java libraries
├── maven-hosted-snapshots     → Development builds
└── maven-group-public         → Combined public access

JavaScript/npm:
├── npm-proxy-registry         → npm registry cache
├── npm-hosted-company         → Private npm packages
└── npm-group-public           → Combined public access

Python/PyPI:
├── pypi-proxy-index          → PyPI cache
├── pypi-hosted-company       → Private Python packages  
└── pypi-group-public         → Combined public access

Docker:
├── docker-proxy-hub          → Docker Hub cache
├── docker-hosted-company     → Private images
└── docker-group-public       → Combined public access
```

#### **Team Structure & Security**:
```
Teams and Access:
├── Frontend Team (React)      → Full access to npm, read-only to Maven
├── Backend Team (Spring)      → Full access to Maven, read-only to npm
├── DevOps Team               → Full access to Docker, admin to all
├── QA Team                   → Read-only access to release repositories
└── External Contractors      → Limited access to specific project repos
```

#### **CI/CD Integration**:
```yaml
# Jenkins Pipeline Example
pipeline {
    agent any
    
    environment {
        NEXUS_URL = 'http://nexus.company.com:8081'
        NEXUS_CREDENTIAL_ID = 'nexus-credentials'
    }
    
    stages {
        stage('Build') {
            steps {
                // Maven build using Nexus
                sh 'mvn clean compile -s settings.xml'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test -s settings.xml'
            }
        }
        
        stage('Package') {
            steps {
                sh 'mvn package -s settings.xml'
            }
        }
        
        stage('Deploy to Nexus') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'develop') {
                        // Deploy snapshots
                        sh 'mvn deploy -s settings.xml -DskipTests'
                    } else if (env.BRANCH_NAME == 'main') {
                        // Deploy releases
                        sh 'mvn deploy -s settings.xml -DskipTests -P release'
                    }
                }
            }
        }
        
        stage('Docker Build & Push') {
            steps {
                script {
                    def image = docker.build("nexus.company.com:8083/myapp:${env.BUILD_NUMBER}")
                    docker.withRegistry('http://nexus.company.com:8083', NEXUS_CREDENTIAL_ID) {
                        image.push()
                        image.push("latest")
                    }
                }
            }
        }
    }
}
```

#### **Developer Workflow**:
```bash
# Developer's daily workflow

# 1. Start development (fast - cached dependencies)
mvn clean install          # Downloads from local Nexus proxy
npm install               # Downloads from local Nexus proxy

# 2. Build and test locally
mvn test                  # Uses cached dependencies
npm test                  # Uses cached dependencies

# 3. Deploy snapshot for team testing
mvn deploy                # Pushes to nexus-hosted-snapshots

# 4. Create Docker image for integration testing
docker build -t myapp:dev .
docker tag myapp:dev nexus.company.com:8083/myapp:dev
docker push nexus.company.com:8083/myapp:dev
```

### **Results**:
- ⚡ **Build time reduction**: 60-70% faster builds
- 💰 **Bandwidth savings**: 80% reduction in external traffic
- 🔐 **Security improvement**: All dependencies scanned and approved
- 📈 **Developer productivity**: Less time waiting, more time coding

---

## Use Case 2: Enterprise with Microservices

### **Scenario**:
Large enterprise (500+ developers) with 100+ microservices, strict security requirements, multiple environments (dev/staging/prod), and regulatory compliance needs.

### **Requirements**:
- Environment isolation (dev/staging/prod)
- Regulatory compliance and audit trails
- High availability and disaster recovery
- Enterprise authentication (Active Directory)
- Automated vulnerability scanning
- License compliance

### **Implementation**:

#### **Multi-Environment Architecture**:
```
Environment Separation:

Development:
├── maven-proxy-central-dev
├── maven-hosted-snapshots-dev  
├── npm-proxy-registry-dev
├── docker-proxy-hub-dev
└── maven-group-dev

Staging:
├── maven-proxy-central-staging
├── maven-hosted-releases-staging
├── npm-proxy-registry-staging  
├── docker-proxy-hub-staging
└── maven-group-staging

Production:
├── maven-proxy-central-prod
├── maven-hosted-releases-prod (approved versions only)
├── npm-hosted-approved-prod
├── docker-hosted-approved-prod
└── maven-group-prod
```

#### **Promotion Pipeline**:
```
Artifact Promotion Flow:

Developer Commit
       ↓
Build & Test in DEV
       ↓
Deploy to DEV Environment  
       ↓
QA Testing & Approval
       ↓
Promote to STAGING
       ↓  
Security & Compliance Scan
       ↓
Promote to PRODUCTION
```

#### **Security Implementation**:
```
Active Directory Integration:
├── AD Group: "Nexus-Developers"     → Role: developer-role
├── AD Group: "Nexus-DevOps"         → Role: devops-role  
├── AD Group: "Nexus-QA"             → Role: qa-role
├── AD Group: "Nexus-Security"       → Role: security-role
└── AD Group: "Nexus-Admins"         → Role: admin-role

Repository Access Matrix:
                    │ DEV │ STAGING │ PROD │
├── Developers      │ R/W │    R    │  R   │
├── QA Team         │  R  │   R/W   │  R   │  
├── DevOps          │ R/W │   R/W   │ R/W  │
├── Security Team   │  R  │    R    │ R/W  │
└── Admins          │ ALL │   ALL   │ ALL  │
```

#### **Compliance & Auditing**:
```groovy
// Groovy script for compliance reporting
import org.sonatype.nexus.repository.storage.*

// Generate compliance report
def auditReport = [:]
def repositories = repository.repositoryManager.browse()

repositories.each { repo ->
    if (repo.type.value == 'hosted') {
        def components = repository.search.browse(Query.builder()
            .where('repository_name').eq(repo.name)
            .build())
        
        components.each { component ->
            auditReport[component.name()] = [
                version: component.version(),
                uploadDate: component.dateCreated(),
                uploader: component.attributes().get('nexus.uploadedBy'),
                repository: repo.name
            ]
        }
    }
}

// Export to compliance system
return auditReport
```

#### **High Availability Setup**:
```
Load Balancer (nginx/HAProxy)
            ↓
    ┌───────────────┐
    │   Nexus-1     │ ←→ Shared Database (PostgreSQL)
    │  (Active)     │    
    └───────────────┘    
            ↕              
    ┌───────────────┐    ←→ Shared File Storage (NFS/S3)
    │   Nexus-2     │
    │  (Standby)    │
    └───────────────┘
```

### **Disaster Recovery Strategy**:
```bash
#!/bin/bash
# Automated backup and DR script

# 1. Database backup
pg_dump nexus_db > /backup/nexus_db_$(date +%Y%m%d).sql

# 2. Blob store backup (to S3)  
aws s3 sync /nexus-data/blobs/ s3://nexus-backup-bucket/blobs/

# 3. Configuration backup
tar -czf /backup/nexus-config_$(date +%Y%m%d).tar.gz /nexus-data/etc/

# 4. Test DR site connectivity
curl -f http://nexus-dr.company.com:8081/service/rest/v1/status || alert_team

# 5. Replicate to DR site
rsync -av /backup/ dr-site:/backup/
```

---

## Use Case 3: Open Source Project Hosting

### **Scenario**:
Technology company that creates and maintains several open-source projects, needs to distribute artifacts publicly while maintaining private development repositories.

### **Requirements**:
- Public artifact distribution
- Private development repositories
- Community contribution support
- Multiple artifact formats
- Integration with public registries

### **Implementation**:

#### **Public/Private Repository Strategy**:
```
Public Repositories (Anonymous Access):
├── maven-hosted-public           → Public Maven artifacts
├── npm-hosted-public            → Public npm packages
├── docker-hosted-public         → Public Docker images
└── pypi-hosted-public          → Public Python packages

Private Development:
├── maven-hosted-dev             → Development snapshots
├── npm-hosted-dev               → Development packages  
├── docker-hosted-dev            → Development images
└── staging-repositories         → Pre-release testing

Mirror/Proxy for Dependencies:
├── maven-proxy-central
├── npm-proxy-registry
├── docker-proxy-hub
└── pypi-proxy-index
```

#### **Release Pipeline**:
```yaml
# GitHub Actions workflow for open source release
name: Release to Nexus

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Set up JDK
      uses: actions/setup-java@v2
      with:
        java-version: '11'
        
    - name: Build and test
      run: mvn clean verify
      
    - name: Deploy to private staging
      run: mvn deploy -s .github/settings.xml -P staging
      env:
        NEXUS_USERNAME: ${{ secrets.NEXUS_USERNAME }}
        NEXUS_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
        
    - name: Run integration tests
      run: mvn integration-test -P staging-test
      
    - name: Promote to public repository
      run: mvn deploy -s .github/settings.xml -P public-release
      env:
        NEXUS_USERNAME: ${{ secrets.NEXUS_USERNAME }}
        NEXUS_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
        
    - name: Sync to Maven Central
      run: mvn nexus-staging:release -P central-sync
```

#### **Community Access Configuration**:
```
Public Repository Access:
├── Anonymous users    → Read-only access to public repos
├── Contributors       → Read access + upload to staging  
├── Maintainers        → Full access to public repos
└── Core team          → Full access to all repos

Authentication Sources:
├── GitHub OAuth       → For community contributors
├── Corporate LDAP     → For internal developers
└── Local accounts     → For service accounts
```

---

## Use Case 4: Financial Services (Highly Regulated)

### **Scenario**:
Bank with strict regulatory requirements, air-gapped networks, and complex approval processes for external dependencies.

### **Requirements**:
- Air-gapped environment support
- Formal approval process for external dependencies
- Complete audit trails
- Vulnerability management
- License compliance
- Segregation of duties

### **Implementation**:

#### **Air-Gapped Architecture**:
```
Internet-Connected Zone:
├── Nexus Staging Instance
├── Security Scanning Tools  
├── License Analysis Tools
└── Approval Workflow System

Air-Gapped Production Zone:  
├── Nexus Production Instance
├── Internal Development
├── Testing Environments
└── Production Systems

Transfer Process:
Internet → Security Scan → Approval → Physical Transfer → Production
```

#### **Approval Workflow**:
```
Dependency Approval Process:

1. Developer Request
   └── Submit dependency request with business justification

2. Security Review  
   ├── Vulnerability scan (CVE database)
   ├── Source code review (if available)
   └── Security team approval

3. Legal Review
   ├── License compatibility check
   ├── Legal compliance review  
   └── Legal team approval

4. Architecture Review
   ├── Technical fit assessment
   ├── Performance impact analysis
   └── Architecture team approval

5. Final Approval & Transfer
   ├── Management sign-off
   ├── Physical media transfer
   └── Production deployment
```

#### **Audit Trail Implementation**:
```sql
-- Audit database schema
CREATE TABLE nexus_audit_log (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL,
    user_id VARCHAR(100) NOT NULL,
    action VARCHAR(50) NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id VARCHAR(200) NOT NULL,
    old_value TEXT,
    new_value TEXT,
    ip_address INET,
    user_agent TEXT,
    approval_id VARCHAR(100),
    business_justification TEXT
);

-- Track all artifact access
CREATE TABLE artifact_access_log (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL,
    user_id VARCHAR(100) NOT NULL,
    artifact_path VARCHAR(500) NOT NULL,
    action VARCHAR(20) NOT NULL, -- DOWNLOAD, UPLOAD, DELETE
    success BOOLEAN NOT NULL,
    file_size BIGINT,
    checksum VARCHAR(128),
    project_code VARCHAR(50)
);
```

#### **Compliance Reporting**:
```groovy
// Monthly compliance report generator
import groovy.json.JsonBuilder
import java.text.SimpleDateFormat

def generateComplianceReport() {
    def startDate = new Date() - 30 // Last 30 days
    def report = [:]
    
    // Repository activity summary
    def repositories = repository.repositoryManager.browse()
    repositories.each { repo ->
        def stats = [
            totalArtifacts: 0,
            newArtifacts: 0,
            totalDownloads: 0,
            uniqueUsers: [] as Set
        ]
        
        // Query repository statistics
        def components = repository.search.browse(Query.builder()
            .where('repository_name').eq(repo.name)
            .and('last_updated').gte(startDate)
            .build())
            
        components.each { component ->
            stats.totalArtifacts++
            if (component.lastModified() > startDate) {
                stats.newArtifacts++
            }
        }
        
        report[repo.name] = stats
    }
    
    // Compliance violations
    report.violations = findComplianceViolations()
    
    // Export report
    def json = new JsonBuilder(report)
    return json.toPrettyString()
}

def findComplianceViolations() {
    // Check for unapproved artifacts, license violations, etc.
    return []
}
```

---

## Use Case 5: DevOps and Container-First Organization

### **Scenario**:
Cloud-native company using Kubernetes, Docker heavily, with GitOps workflows and infrastructure as code.

### **Requirements**:
- Container registry functionality
- Helm chart repository
- Infrastructure as code artifacts
- GitOps integration
- Multi-cluster support

### **Implementation**:

#### **Container-Centric Repository Design**:
```
Container Ecosystem:
├── docker-proxy-hub              → Docker Hub cache
├── docker-proxy-gcr              → Google Container Registry cache
├── docker-proxy-quay             → Quay.io cache
├── docker-hosted-base-images     → Approved base images
├── docker-hosted-app-images      → Application images
├── docker-hosted-security        → Security-scanned images
└── docker-group-all              → Combined access

Helm Charts:
├── helm-proxy-stable             → Helm stable charts
├── helm-proxy-bitnami           → Bitnami charts
├── helm-hosted-company          → Internal charts
└── helm-group-all               → Combined access

Infrastructure as Code:
├── raw-hosted-terraform         → Terraform modules
├── raw-hosted-ansible           → Ansible playbooks  
├── raw-hosted-k8s-manifests     → Kubernetes YAML
└── raw-hosted-scripts           → Deployment scripts
```

#### **GitOps Integration**:
```yaml
# ArgoCD Application manifest
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservice-app
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: http://nexus.company.com:8081/repository/helm-group-all/
    chart: microservice-chart
    targetRevision: "1.2.3"
    helm:
      parameters:
      - name: image.repository  
        value: nexus.company.com:8082/microservice-app
      - name: image.tag
        value: "v1.2.3"
        
  destination:
    server: https://kubernetes.default.svc
    namespace: production
    
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

#### **Multi-Cluster Image Distribution**:
```bash
#!/bin/bash
# Image promotion across clusters

IMAGE_NAME="myapp"
VERSION="v1.2.3"
SOURCE_REGISTRY="nexus.company.com:8082"
CLUSTERS=("dev-cluster" "staging-cluster" "prod-cluster")

# Build and push to development
docker build -t ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-dev .
docker push ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-dev

# Run security scan
trivy image ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-dev

# If scan passes, promote to staging
if [ $? -eq 0 ]; then
    docker tag ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-dev \
               ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-staging
    docker push ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-staging
    
    # Deploy to staging cluster
    kubectl --context=staging-cluster set image \
        deployment/${IMAGE_NAME} \
        ${IMAGE_NAME}=${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-staging
fi

# After staging approval, promote to production
promote_to_production() {
    docker tag ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}-staging \
               ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}
    docker push ${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}
    
    # Update production deployment
    kubectl --context=prod-cluster set image \
        deployment/${IMAGE_NAME} \
        ${IMAGE_NAME}=${SOURCE_REGISTRY}/${IMAGE_NAME}:${VERSION}
}
```

#### **Infrastructure as Code Workflow**:
```hcl
# Terraform module stored in Nexus
# nexus.company.com:8081/repository/raw-hosted-terraform/modules/vpc/main.tf

terraform {
  source = "http://nexus.company.com:8081/repository/raw-hosted-terraform/modules/vpc//v1.0.0"
}

inputs = {
  vpc_cidr = "10.0.0.0/16"
  availability_zones = ["us-west-2a", "us-west-2b", "us-west-2c"]
  enable_nat_gateway = true
  
  tags = {
    Environment = "production"
    Project     = "ecommerce"
    ManagedBy   = "terraform"
  }
}
```

---

## Implementation Best Practices Summary

### 1. **Start Small, Scale Gradually**
```
Phase 1: Basic proxy repositories for common dependencies
Phase 2: Add hosted repositories for internal artifacts  
Phase 3: Implement security and access controls
Phase 4: Add advanced features (scanning, compliance, HA)
```

### 2. **Repository Naming Standards**
```
Pattern: {format}-{type}-{purpose}-{environment}
Examples:
├── maven-proxy-central-prod
├── docker-hosted-apps-staging
├── npm-group-public-dev
└── helm-hosted-internal-prod
```

### 3. **Security Implementation Order**
```
1. Change default passwords
2. Disable anonymous access for hosted repos
3. Implement basic RBAC
4. Integrate with corporate authentication
5. Add vulnerability scanning
6. Implement audit logging
```

### 4. **Performance Optimization**
```
1. Configure appropriate JVM settings
2. Use separate blob stores per format
3. Implement cleanup policies
4. Monitor and tune database performance
5. Consider read replicas for high-traffic scenarios
```

These real-world use cases and implementation patterns provide a roadmap for successfully deploying Nexus Repository Manager in any organization!