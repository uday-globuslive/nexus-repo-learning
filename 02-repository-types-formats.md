# Repository Types and Formats - Deep Dive

## Repository Types Explained

Understanding repository types is crucial - they determine how Nexus handles your artifacts and where they come from.

### 1. Proxy Repositories 📡

**Purpose**: Acts as a caching layer for external repositories

**How it works**:
1. Developer requests `lodash@4.17.21` from npm
2. Nexus checks if it's already cached locally  
3. If not cached: Downloads from npmjs.com and stores locally
4. If cached: Serves immediately from local storage
5. Future requests = instant delivery

**Benefits**:
- ⚡ **Speed**: First download slow, subsequent downloads instant
- 🔒 **Reliability**: Works offline after initial download
- 💰 **Bandwidth**: Saves internet bandwidth significantly
- 🛡️ **Security**: Can block malicious packages at proxy level

**Common Proxy Repositories**:
```
Maven Central Proxy    → https://repo1.maven.org/maven2/
npm Registry Proxy     → https://registry.npmjs.org/
Docker Hub Proxy       → https://registry-1.docker.io/
PyPI Proxy            → https://pypi.org/simple/
NuGet Gallery Proxy    → https://api.nuget.org/v3/index.json
```

**Real Example**:
```xml
<!-- Before Nexus: Downloads from internet every time -->
<repositories>
    <repository>
        <id>central</id>
        <url>https://repo1.maven.org/maven2/</url>
    </repository>
</repositories>

<!-- After Nexus: Downloads via your proxy (cached locally) -->
<repositories>
    <repository>
        <id>nexus</id>
        <url>http://your-nexus:8081/repository/maven-central-proxy/</url>
    </repository>
</repositories>
```

### 2. Hosted Repositories 🏠

**Purpose**: Store your organization's private artifacts

**Use Cases**:
- Private company libraries
- Custom Docker images
- Internal tools and utilities
- Forked open-source projects with modifications
- Artifacts that shouldn't be public

**Example Scenarios**:
```bash
# Publishing your company's private Java library
mvn deploy  # Uploads to your hosted Maven repository

# Storing custom Docker images  
docker push nexus.company.com:8082/myapp:1.0.0

# Publishing private npm packages
npm publish --registry=http://nexus.company.com:8081/repository/npm-hosted/
```

**Benefits**:
- 🔐 **Privacy**: Keep proprietary code internal
- 🎯 **Control**: Full control over versions and access
- 📊 **Tracking**: Monitor usage of internal libraries
- 🚀 **Distribution**: Easy way to share code across teams

### 3. Group Repositories 📦

**Purpose**: Combine multiple repositories into a single endpoint

**Why needed**: Instead of configuring 5 different repository URLs, developers use just 1

**Example Structure**:
```
Maven Group Repository
├── Maven Central Proxy      (external dependencies)
├── JCenter Proxy           (external dependencies)  
├── Company Hosted Repo     (internal libraries)
└── Team-Specific Hosted    (team projects)
```

**Developer Experience**:
```xml
<!-- Without Groups: Multiple repositories -->
<repositories>
    <repository><id>central</id><url>http://nexus:8081/.../maven-central/</url></repository>
    <repository><id>jcenter</id><url>http://nexus:8081/.../jcenter/</url></repository>
    <repository><id>company</id><url>http://nexus:8081/.../maven-hosted/</url></repository>
</repositories>

<!-- With Groups: Single endpoint -->
<repositories>
    <repository>
        <id>nexus-group</id>
        <url>http://nexus:8081/repository/maven-group/</url>
    </repository>
</repositories>
```

**Search Order**: Nexus searches repositories in the order you configure them in the group.

## Supported Formats Deep Dive

### Maven Format (Java Ecosystem)

**What it handles**:
- `.jar` files (Java libraries)
- `.war` files (Web applications)  
- `.pom` files (Project metadata)
- `.aar` files (Android libraries)

**Typical Setup**:
```
Maven Repositories:
├── maven-central (proxy)      → Maven Central
├── maven-hosted (hosted)      → Your Java libraries  
└── maven-group (group)        → Combines both
```

**Real Configuration Example**:
```xml
<!-- settings.xml -->
<settings>
    <mirrors>
        <mirror>
            <id>nexus</id>
            <mirrorOf>*</mirrorOf>
            <url>http://nexus.company.com:8081/repository/maven-group/</url>
        </mirror>
    </mirrors>
</settings>
```

### npm Format (Node.js Ecosystem)

**What it handles**:
- Node.js packages (`.tgz` files)
- Package metadata (`package.json`)
- Scoped packages (`@company/my-package`)

**Typical Setup**:
```
npm Repositories:
├── npm-proxy (proxy)          → npmjs.com
├── npm-hosted (hosted)        → Your private packages
└── npm-group (group)          → Combines both
```

**Real Configuration Example**:
```bash
# .npmrc file
registry=http://nexus.company.com:8081/repository/npm-group/

# Publishing to hosted repository
npm publish --registry=http://nexus.company.com:8081/repository/npm-hosted/
```

### Docker Format (Container Images)

**What it handles**:
- Docker images (layers + manifests)
- Multi-architecture images
- Image tags and metadata

**Typical Setup**:
```
Docker Repositories:
├── docker-hub-proxy (proxy)   → Docker Hub
├── docker-hosted (hosted)     → Your private images
└── docker-group (group)       → Combines both
```

**Real Configuration Example**:
```bash
# Configure Docker client
echo '{"insecure-registries":["nexus.company.com:8082"]}' > /etc/docker/daemon.json

# Pull through proxy (cached locally)
docker pull nexus.company.com:8082/nginx:latest

# Push to hosted repository  
docker tag myapp:1.0 nexus.company.com:8083/myapp:1.0
docker push nexus.company.com:8083/myapp:1.0
```

### PyPI Format (Python Ecosystem)

**What it handles**:
- Python packages (`.whl`, `.tar.gz` files)
- Package metadata and dependencies

**Configuration Example**:
```bash
# pip.conf
[global]
index-url = http://nexus.company.com:8081/repository/pypi-group/simple/
trusted-host = nexus.company.com
```

### NuGet Format (.NET Ecosystem)

**What it handles**:
- .NET packages (`.nupkg` files)
- Package dependencies and metadata

**Configuration Example**:
```xml
<!-- NuGet.Config -->
<configuration>
  <packageSources>
    <add key="nexus" value="http://nexus.company.com:8081/repository/nuget-group/" />
  </packageSources>
</configuration>
```

## Repository Configuration Best Practices

### 1. Naming Conventions
```
Format: {format}-{type}-{purpose}

Examples:
├── maven-proxy-central
├── maven-hosted-company
├── maven-group-public
├── npm-proxy-registry  
├── npm-hosted-private
├── docker-proxy-hub
└── docker-hosted-company
```

### 2. Repository Ordering in Groups

**Recommended Order**:
1. **Hosted repositories first** (fastest, your own artifacts)
2. **Frequently used proxies** (Maven Central, npm registry)  
3. **Less common proxies** (specialized repositories)

### 3. Storage Configuration

**Blob Store Strategy**:
```
Production Setup:
├── default-blob-store     → System configurations
├── maven-blob-store      → All Maven artifacts
├── npm-blob-store        → All npm packages
├── docker-blob-store     → All Docker images
└── backup-blob-store     → Backup storage
```

## Common Repository Patterns

### Pattern 1: Development Team Setup
```
Team "Frontend":
├── npm-proxy-registry    → External npm packages
├── npm-hosted-frontend   → Team's private packages  
└── npm-group-frontend    → Combined endpoint

Team "Backend":  
├── maven-proxy-central   → External Java libraries
├── maven-hosted-backend  → Team's private libraries
└── maven-group-backend   → Combined endpoint
```

### Pattern 2: Environment-Based Setup
```
Development Environment:
├── maven-proxy-central
├── maven-hosted-snapshots
└── maven-group-dev

Production Environment:
├── maven-proxy-central  
├── maven-hosted-releases
└── maven-group-prod
```

### Pattern 3: Multi-Format Setup
```
Microservices Organization:
├── maven-* (Java services)
├── npm-* (React frontends)  
├── docker-* (Container images)
├── pypi-* (Python services)
└── helm-* (Kubernetes deployments)
```

## Repository Health Monitoring

### Key Metrics to Track:
- **Cache hit ratio**: How often proxy serves from cache vs downloads
- **Storage usage**: Monitor disk space per repository
- **Download frequency**: Which artifacts are most popular  
- **Upload activity**: Track internal artifact publishing

### Cleanup Policies:
```
Automated Cleanup Rules:
├── Delete snapshots older than 30 days
├── Keep only last 5 versions of releases
├── Remove unused proxy cache after 90 days
└── Limit Docker layers to 100GB total
```

This comprehensive understanding of repository types and formats gives you the foundation to design an effective Nexus architecture for any organization!