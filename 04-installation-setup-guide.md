# Installation and Setup Guide - Complete Walkthrough

## System Requirements

### Minimum Hardware Requirements:
```
Production Environment:
├── CPU: 4+ cores recommended  
├── RAM: 8GB minimum, 16GB+ recommended
├── Storage: 100GB+ for repositories  
├── Network: 1Gbps+ recommended
└── OS: Windows Server/Linux (64-bit)

Development Environment:
├── CPU: 2+ cores
├── RAM: 4GB minimum
├── Storage: 50GB+
└── Network: Standard broadband
```

### Software Prerequisites:
```
Required:
├── Java 8 or 11 (OpenJDK or Oracle JDK)
├── 64-bit operating system
└── Web browser (Chrome, Firefox, Safari, Edge)

Optional but Recommended:
├── Reverse proxy (nginx, Apache HTTP Server)
├── SSL certificates
├── Monitoring tools (Prometheus, Grafana)
└── Backup solution
```

## Installation Methods

### Method 1: Docker (Recommended for Testing/Development)

#### **Step 1: Install Docker**
```powershell
# Windows (run as Administrator)
# Download Docker Desktop from https://docker.com/products/docker-desktop

# Verify installation
docker --version
docker-compose --version
```

#### **Step 2: Run Nexus Container**
```powershell
# Create Nexus data directory  
mkdir C:\nexus-data

# Run Nexus container
docker run -d `
  --name nexus `
  -p 8081:8081 `
  -v C:\nexus-data:/nexus-data `
  sonatype/nexus3:latest

# Check if container is running
docker ps

# View logs
docker logs nexus

# Get admin password (first time setup)
docker exec nexus cat /nexus-data/admin.password
```

#### **Step 3: Access Nexus Web Interface**
```
URL: http://localhost:8081
Username: admin  
Password: [from admin.password file]
```

### Method 2: Direct Installation (Production)

#### **Step 1: Download Nexus**
```powershell
# Download latest version from Sonatype
# https://help.sonatype.com/repomanager3/download

# Example for Windows:
Invoke-WebRequest -Uri "https://download.sonatype.com/nexus/3/nexus-3.x.x-xx-win64.zip" -OutFile "nexus.zip"

# Extract to installation directory
Expand-Archive -Path "nexus.zip" -DestinationPath "C:\Program Files\"
```

#### **Step 2: Configure Java**
```powershell
# Set JAVA_HOME environment variable
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk-11", "Machine")

# Verify Java installation
java -version
```

#### **Step 3: Configure Nexus**
```powershell
# Navigate to Nexus directory
cd "C:\Program Files\nexus-3.x.x-xx\bin"

# Install as Windows service
.\nexus.exe /install

# Start Nexus service  
.\nexus.exe /start

# Check service status
Get-Service nexus
```

#### **Step 4: Initial Configuration**
```powershell
# Find admin password
Get-Content "C:\ProgramData\nexus3\admin.password"

# Access web interface
# http://localhost:8081
```

## Initial Setup Wizard

### Step 1: Admin Password Setup
```
1. Navigate to http://localhost:8081
2. Click "Sign In" 
3. Username: admin
4. Password: [from admin.password file]
5. Follow setup wizard to create new admin password
6. Choose whether to enable anonymous access
```

### Step 2: Configure Anonymous Access
```
Recommendation:
├── Enable for proxy repositories (faster downloads)
├── Disable for hosted repositories (security)
└── Can be changed later per repository
```

### Step 3: License Agreement
```
Accept Sonatype License Agreement
(Required for Nexus OSS usage)
```

## Essential Configuration

### 1. Configure Base URL
```
Administration → System → HTTP
├── Base URL: http://nexus.company.com:8081
├── Force Base URL: ☑️ (recommended)
└── User Agent Customization: Optional
```

### 2. Configure Email Settings (SMTP)
```
Administration → System → Email Server
├── Enabled: ☑️
├── Host: smtp.company.com
├── Port: 587 (or 25, 465)
├── Username: nexus@company.com  
├── Password: [email password]
├── From Address: nexus@company.com
├── Subject Prefix: [Nexus]
└── Enable STARTTLS: ☑️
```

### 3. Configure Blob Stores
```
Administration → Repository → Blob Stores

Create Production Blob Stores:
├── maven-blob-store     → Path: /opt/nexus-data/blobs/maven
├── npm-blob-store       → Path: /opt/nexus-data/blobs/npm  
├── docker-blob-store    → Path: /opt/nexus-data/blobs/docker
└── default-blob-store   → Path: /opt/nexus-data/blobs/default
```

## Create Your First Repositories

### 1. Maven Central Proxy Repository
```
Administration → Repository → Repositories → Create Repository

Repository Type: maven2 (proxy)
Name: maven-central-proxy
Remote Storage: https://repo1.maven.org/maven2/
Blob Store: maven-blob-store
Strict Content Type Validation: ☑️
```

### 2. Maven Hosted Repository  
```
Repository Type: maven2 (hosted)
Name: maven-hosted-releases
Version Policy: Release
Layout Policy: Strict  
Blob Store: maven-blob-store
Deployment Policy: Allow Redeploy
```

### 3. Maven Group Repository
```
Repository Type: maven2 (group)
Name: maven-group
Group Members:
├── maven-hosted-releases
└── maven-central-proxy
Blob Store: maven-blob-store
```

### 4. npm Registry Proxy
```
Repository Type: npm (proxy)  
Name: npm-registry-proxy
Remote Storage: https://registry.npmjs.org
Blob Store: npm-blob-store
```

### 5. Docker Hub Proxy
```
Repository Type: docker (proxy)
Name: docker-hub-proxy  
Remote Storage: https://registry-1.docker.io
Docker Index: Use Docker Hub
HTTP Port: 8082 (for docker pull)
Enable Docker V1 API: ☑️
Blob Store: docker-blob-store
```

## Client Configuration

### Maven Configuration

#### **settings.xml** (Global Configuration):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
  
  <!-- Nexus Repository Manager -->
  <mirrors>
    <mirror>
      <id>nexus</id>
      <mirrorOf>*</mirrorOf>
      <url>http://nexus.company.com:8081/repository/maven-group/</url>
    </mirror>
  </mirrors>
  
  <!-- Authentication -->
  <servers>
    <server>
      <id>nexus</id>
      <username>${nexus.username}</username>
      <password>${nexus.password}</password>
    </server>
  </servers>
  
  <!-- Profiles -->
  <profiles>
    <profile>
      <id>nexus</id>
      <repositories>
        <repository>
          <id>central</id>
          <url>http://central</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <url>http://central</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
  
  <activeProfiles>
    <activeProfile>nexus</activeProfile>
  </activeProfiles>
</settings>
```

#### **pom.xml** (Project Configuration):
```xml
<project>
  <!-- Distribution Management for Publishing -->
  <distributionManagement>
    <repository>
      <id>nexus</id>
      <name>Releases</name>
      <url>http://nexus.company.com:8081/repository/maven-hosted-releases/</url>
    </repository>
    <snapshotRepository>
      <id>nexus</id>
      <name>Snapshots</name>
      <url>http://nexus.company.com:8081/repository/maven-hosted-snapshots/</url>
    </snapshotRepository>
  </distributionManagement>
</project>
```

### npm Configuration

#### **.npmrc** (Global Configuration):
```bash
# Set registry for all packages
registry=http://nexus.company.com:8081/repository/npm-group/

# Authentication (using auth token)
//nexus.company.com:8081/repository/npm-group/:_authToken=your-auth-token

# Or using username/password (base64 encoded)
//nexus.company.com:8081/repository/npm-group/:username=your-username
//nexus.company.com:8081/repository/npm-group/:_password=base64-encoded-password
//nexus.company.com:8081/repository/npm-group/:email=your-email@company.com

# Always authenticate
//nexus.company.com:8081/repository/npm-group/:always-auth=true
```

### Docker Configuration

#### **daemon.json** (Docker Configuration):
```json
{
  "insecure-registries": [
    "nexus.company.com:8082",
    "nexus.company.com:8083"
  ],
  "registry-mirrors": [
    "http://nexus.company.com:8082"
  ]
}
```

#### **Docker Commands**:
```bash
# Configure Docker authentication
docker login nexus.company.com:8082
Username: your-username  
Password: your-password

# Pull through proxy (cached)
docker pull nexus.company.com:8082/nginx:latest

# Tag and push to hosted repository
docker tag myapp:1.0 nexus.company.com:8083/myapp:1.0
docker push nexus.company.com:8083/myapp:1.0
```

## SSL/TLS Configuration (Production)

### 1. Generate or Obtain SSL Certificate
```powershell
# Option 1: Self-signed certificate (development)
openssl req -newkey rsa:2048 -nodes -keyout nexus.key -x509 -days 365 -out nexus.crt

# Option 2: Let's Encrypt (production)
# Use certbot or similar tool

# Option 3: Corporate CA certificate
# Obtain from your organization's certificate authority
```

### 2. Configure Nexus for HTTPS
```
Edit: nexus-default.properties
├── nexus-args=${jetty.etc}/jetty.xml,${jetty.etc}/jetty-https.xml,${jetty.etc}/jetty-requestlog.xml
├── application-port-ssl=8443
└── application-host=0.0.0.0
```

### 3. Create Jetty HTTPS Configuration
```xml
<!-- jetty-https.xml -->
<?xml version="1.0"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure_9_0.dtd">
<Configure id="Server" class="org.eclipse.jetty.server.Server">
  <Call name="addConnector">
    <Arg>
      <New class="org.eclipse.jetty.server.ServerConnector">
        <Arg name="server"><Ref refid="Server" /></Arg>
        <Arg name="factories">
          <Array type="org.eclipse.jetty.server.ConnectionFactory">
            <Item>
              <New class="org.eclipse.jetty.server.SslConnectionFactory">
                <Arg name="next">http/1.1</Arg>
                <Arg name="sslContextFactory">
                  <New class="org.eclipse.jetty.util.ssl.SslContextFactory$Server">
                    <Set name="keyStorePath">/opt/nexus-3.x.x/etc/ssl/nexus.jks</Set>
                    <Set name="keyStorePassword">password123</Set>
                    <Set name="keyManagerPassword">password123</Set>
                    <Set name="trustStorePath">/opt/nexus-3.x.x/etc/ssl/nexus.jks</Set>
                    <Set name="trustStorePassword">password123</Set>
                  </New>
                </Arg>
              </New>
            </Item>
            <Item>
              <New class="org.eclipse.jetty.server.HttpConnectionFactory">
                <Arg name="config"><Ref refid="httpConfig" /></Arg>
              </New>
            </Item>
          </Array>
        </Arg>
        <Set name="host"><Property name="application-host" /></Set>
        <Set name="port"><Property name="application-port-ssl" default="8443" /></Set>
      </New>
    </Arg>
  </Call>
</Configure>
```

## Performance Tuning

### JVM Settings
```bash
# Edit nexus.vmoptions
-Xms4G
-Xmx8G
-XX:MaxDirectMemorySize=3G
-XX:+UseG1GC
-XX:+UnlockDiagnosticVMOptions
-XX:+LogVMOutput
-XX:LogFile=../sonatype-work/nexus3/log/jvm.log
-Djava.net.preferIPv4Stack=true
-Dkaraf.home=.
-Dkaraf.base=.
-Dkaraf.etc=etc/karaf
-Djava.util.logging.config.file=etc/karaf/java.util.logging.properties
-Dkaraf.data=../sonatype-work/nexus3
-Dkaraf.log=../sonatype-work/nexus3/log
-Djava.io.tmpdir=../sonatype-work/nexus3/tmp
```

### Database Configuration (PostgreSQL)
```bash
# For production, migrate from H2 to PostgreSQL

# 1. Install PostgreSQL
# 2. Create database and user
# 3. Configure nexus.properties:
nexus.datastore.enabled=true
nexus.datastore.nexus.jdbcUrl=jdbc:postgresql://localhost:5432/nexus
nexus.datastore.nexus.username=nexus
nexus.datastore.nexus.password=nexus_password
```

## Monitoring and Health Checks

### Built-in Health Checks
```
URL: http://nexus:8081/service/rest/v1/status
Response: {"healthy": true, "reasons": []}

Endpoints:
├── /service/rest/v1/status        → Overall health
├── /service/metrics               → Metrics (requires authentication)
└── /service/rest/atlas/system-information → System info
```

### Log Files Locations
```
Windows:
├── Application Logs: %PROGRAMDATA%\nexus3\log\
├── JVM Logs: %PROGRAMDATA%\nexus3\log\jvm.log
└── Audit Logs: %PROGRAMDATA%\nexus3\log\audit\

Linux:
├── Application Logs: /opt/sonatype-work/nexus3/log/
├── JVM Logs: /opt/sonatype-work/nexus3/log/jvm.log  
└── Audit Logs: /opt/sonatype-work/nexus3/log/audit/
```

## Backup Strategy

### What to Backup:
```
Critical Data:
├── Database (H2 or PostgreSQL)     → User accounts, repository configs
├── Blob stores                     → Actual artifacts  
├── Configuration files             → nexus.properties, etc.
├── SSL certificates               → Security certificates
└── Custom scripts                 → Groovy scripts, etc.
```

### Backup Script Example:
```powershell
# Windows PowerShell backup script
$BackupDate = Get-Date -Format "yyyyMMdd-HHmmss"
$BackupPath = "C:\Backups\Nexus\$BackupDate"

# Create backup directory
New-Item -ItemType Directory -Path $BackupPath

# Stop Nexus service
Stop-Service nexus

# Copy data directory
Copy-Item -Path "C:\ProgramData\nexus3" -Destination "$BackupPath\nexus3" -Recurse

# Copy installation directory  
Copy-Item -Path "C:\Program Files\nexus-3.x.x-xx" -Destination "$BackupPath\nexus-install" -Recurse

# Start Nexus service
Start-Service nexus

# Compress backup
Compress-Archive -Path "$BackupPath\*" -DestinationPath "$BackupPath.zip"
```

## Troubleshooting Common Issues

### Issue 1: Nexus Won't Start
```powershell
# Check logs
Get-Content "C:\ProgramData\nexus3\log\nexus.log" -Tail 50

# Common solutions:
├── Verify Java installation and JAVA_HOME
├── Check port 8081 availability: netstat -an | findstr 8081
├── Verify sufficient disk space
└── Check file permissions on data directory
```

### Issue 2: Performance Issues
```bash
# Monitor JVM memory usage
jstat -gc [nexus-pid] 5s

# Check database performance  
# Monitor blob store I/O
# Review cleanup policies
```

### Issue 3: Authentication Problems
```bash
# Reset admin password
rm /nexus-data/admin.password
# Restart Nexus, new password will be generated
```

This comprehensive installation and setup guide will get you from zero to a fully functional Nexus Repository Manager!