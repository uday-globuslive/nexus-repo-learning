# Practical Examples and Configurations

## Complete Maven Project Setup

### 1. Maven Settings Configuration

#### **Global settings.xml** (Location: `%USERPROFILE%\.m2\settings.xml`):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <!-- Local repository location -->
  <localRepository>${user.home}/.m2/repository</localRepository>

  <!-- Nexus mirrors configuration -->
  <mirrors>
    <mirror>
      <id>nexus-central</id>
      <name>Nexus Central Mirror</name>
      <url>http://nexus.company.com:8081/repository/maven-group/</url>
      <mirrorOf>central</mirrorOf>
    </mirror>
    <mirror>
      <id>nexus-public</id>
      <name>Nexus Public Mirror</name>  
      <url>http://nexus.company.com:8081/repository/maven-group/</url>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>

  <!-- Authentication credentials -->
  <servers>
    <server>
      <id>nexus</id>
      <username>${env.NEXUS_USERNAME}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
    <server>
      <id>nexus-snapshots</id>
      <username>${env.NEXUS_USERNAME}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
    <server>
      <id>nexus-releases</id>
      <username>${env.NEXUS_USERNAME}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
  </servers>

  <!-- Active profiles -->
  <profiles>
    <profile>
      <id>nexus</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      
      <!-- Repository configuration -->
      <repositories>
        <repository>
          <id>central</id>
          <name>Central Repository</name>
          <url>http://nexus.company.com:8081/repository/maven-group/</url>
          <layout>default</layout>
          <releases>
            <enabled>true</enabled>
            <updatePolicy>never</updatePolicy>
          </releases>
          <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
          </snapshots>
        </repository>
      </repositories>
      
      <!-- Plugin repositories -->
      <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <name>Central Repository</name>
          <url>http://nexus.company.com:8081/repository/maven-group/</url>
          <layout>default</layout>
          <releases>
            <enabled>true</enabled>
            <updatePolicy>never</updatePolicy>
          </releases>
          <snapshots>
            <enabled>false</enabled>
          </snapshots>
        </pluginRepository>
      </pluginRepositories>
      
      <!-- Properties for deployment -->
      <properties>
        <nexus.base.url>http://nexus.company.com:8081</nexus.base.url>
      </properties>
    </profile>
  </profiles>

  <activeProfiles>
    <activeProfile>nexus</activeProfile>
  </activeProfiles>
</settings>
```

### 2. Project pom.xml Configuration

#### **Complete pom.xml Example**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.company</groupId>
    <artifactId>sample-application</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Sample Application</name>
    <description>Sample Spring Boot application with Nexus integration</description>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring.boot.version>2.7.12</spring.boot.version>
    </properties>

    <!-- Distribution management for deployment -->
    <distributionManagement>
        <repository>
            <id>nexus-releases</id>
            <name>Nexus Release Repository</name>
            <url>http://nexus.company.com:8081/repository/maven-hosted-releases/</url>
        </repository>
        <snapshotRepository>
            <id>nexus-snapshots</id>
            <name>Nexus Snapshot Repository</name>
            <url>http://nexus.company.com:8081/repository/maven-hosted-snapshots/</url>
        </snapshotRepository>
    </distributionManagement>

    <!-- Dependencies -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>${spring.boot.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
            <version>${spring.boot.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <version>${spring.boot.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>${spring.boot.version}</version>
            </plugin>
            
            <!-- Maven deploy plugin for Nexus -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-deploy-plugin</artifactId>
                <version>3.0.0</version>
                <configuration>
                    <retryFailedDeploymentCount>3</retryFailedDeploymentCount>
                </configuration>
            </plugin>
            
            <!-- Source and JavaDoc plugins for complete deployment -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-source-plugin</artifactId>
                <version>3.2.1</version>
                <executions>
                    <execution>
                        <id>attach-sources</id>
                        <goals>
                            <goal>jar-no-fork</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <version>3.4.0</version>
                <executions>
                    <execution>
                        <id>attach-javadocs</id>
                        <goals>
                            <goal>jar</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### 3. Maven Commands for Nexus

```bash
# Set environment variables (Windows)
set NEXUS_USERNAME=your-username
set NEXUS_PASSWORD=your-password

# Or use PowerShell
$env:NEXUS_USERNAME="your-username"
$env:NEXUS_PASSWORD="your-password"

# Basic Maven operations
mvn clean install          # Build project using Nexus dependencies
mvn dependency:tree        # Show dependency tree from Nexus
mvn deploy                # Deploy to Nexus (snapshots or releases)
mvn deploy:deploy-file `   # Deploy external JAR to Nexus
  -DgroupId=com.example `
  -DartifactId=my-lib `
  -Dversion=1.0.0 `
  -Dpackaging=jar `
  -Dfile=my-lib-1.0.0.jar `
  -DrepositoryId=nexus-releases `
  -Durl=http://nexus.company.com:8081/repository/maven-hosted-releases/

# Force update from remote repositories
mvn clean install -U

# Skip tests during deployment
mvn deploy -DskipTests

# Deploy with specific profile
mvn deploy -P production
```

---

## Complete npm Project Setup

### 1. npm Configuration Files

#### **.npmrc** (Project-level):
```bash
# Registry configuration
registry=http://nexus.company.com:8081/repository/npm-group/

# Scoped registry (for company packages)
@company:registry=http://nexus.company.com:8081/repository/npm-hosted-company/

# Authentication
//nexus.company.com:8081/repository/npm-group/:_authToken=${NPM_AUTH_TOKEN}
//nexus.company.com:8081/repository/npm-hosted-company/:_authToken=${NPM_AUTH_TOKEN}

# Always authenticate
//nexus.company.com:8081/:always-auth=true

# SSL configuration
strict-ssl=false

# Timeout settings
fetch-timeout=300000
fetch-retries=3

# Cache settings
cache=/tmp/.npm-cache
```

#### **package.json** (Complete Example):
```json
{
  "name": "@company/my-react-app",
  "version": "1.0.0",
  "description": "Sample React application with Nexus integration",
  "main": "src/index.js",
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build", 
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "publish:nexus": "npm publish --registry=http://nexus.company.com:8081/repository/npm-hosted-company/"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.3.0",
    "axios": "^0.27.2",
    "@company/shared-components": "^1.2.0"
  },
  "devDependencies": {
    "react-scripts": "5.0.1",
    "@testing-library/react": "^13.3.0",
    "@testing-library/jest-dom": "^5.16.4",
    "eslint": "^8.22.0",
    "prettier": "^2.7.1"
  },
  "publishConfig": {
    "registry": "http://nexus.company.com:8081/repository/npm-hosted-company/"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/company/my-react-app.git"
  },
  "keywords": ["react", "frontend", "company"],
  "author": "Company Development Team",
  "license": "MIT"
}
```

### 2. npm Commands for Nexus

```bash
# Set authentication token (Windows PowerShell)
$env:NPM_AUTH_TOKEN="your-auth-token"

# Install dependencies from Nexus
npm install

# Install specific package from Nexus  
npm install @company/shared-components

# Publish to Nexus hosted repository
npm publish

# Publish with specific tag
npm publish --tag beta

# Install from specific registry
npm install lodash --registry=http://nexus.company.com:8081/repository/npm-group/

# View package info from Nexus
npm view @company/shared-components --registry=http://nexus.company.com:8081/repository/npm-group/

# Login to Nexus npm registry
npm login --registry=http://nexus.company.com:8081/repository/npm-hosted-company/

# Check current registry
npm config get registry

# Set registry temporarily
npm --registry=http://nexus.company.com:8081/repository/npm-group/ install

# Audit packages (check for vulnerabilities)
npm audit
```

---

## Docker Integration Examples

### 1. Docker Configuration

#### **daemon.json** (Docker Daemon Configuration):
```json
{
  "insecure-registries": [
    "nexus.company.com:8082",
    "nexus.company.com:8083"
  ],
  "registry-mirrors": [
    "http://nexus.company.com:8082"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2"
}
```

### 2. Dockerfile Examples

#### **Multi-stage Dockerfile with Nexus**:
```dockerfile
# Build stage - uses Nexus as Maven mirror
FROM nexus.company.com:8082/maven:3.8.6-openjdk-11 AS builder

WORKDIR /app

# Copy Maven configuration
COPY settings.xml /root/.m2/settings.xml

# Copy source code
COPY pom.xml .
COPY src ./src

# Build application
RUN mvn clean package -DskipTests

# Runtime stage - uses approved base image from Nexus
FROM nexus.company.com:8082/openjdk:11-jre-slim

WORKDIR /app

# Copy application JAR from builder stage
COPY --from=builder /app/target/my-app-*.jar app.jar

# Create non-root user
RUN addgroup --system appgroup && adduser --system appuser --ingroup appgroup
USER appuser

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

# Run application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 3. Docker Commands for Nexus

```bash
# Login to Nexus Docker registry
docker login nexus.company.com:8082
# Username: your-username
# Password: your-password

# Pull image through Nexus proxy (cached)
docker pull nexus.company.com:8082/nginx:latest

# Build image
docker build -t myapp:1.0.0 .

# Tag for Nexus hosted repository
docker tag myapp:1.0.0 nexus.company.com:8083/myapp:1.0.0
docker tag myapp:1.0.0 nexus.company.com:8083/myapp:latest

# Push to Nexus hosted repository
docker push nexus.company.com:8083/myapp:1.0.0
docker push nexus.company.com:8083/myapp:latest

# List images in Nexus (via API)
curl -u username:password \
  "http://nexus.company.com:8081/service/rest/v1/search?repository=docker-hosted&format=docker"

# Delete image from Nexus (via API)
curl -u username:password -X DELETE \
  "http://nexus.company.com:8081/service/rest/v1/components/docker-hosted/myapp/1.0.0"
```

---

## Python/PyPI Integration

### 1. pip Configuration

#### **pip.conf** (Windows: `%APPDATA%\pip\pip.conf`):
```ini
[global]
index-url = http://nexus.company.com:8081/repository/pypi-group/simple/
trusted-host = nexus.company.com
timeout = 60
retries = 3

[install]
find-links = http://nexus.company.com:8081/repository/pypi-hosted-company/simple/
```

#### **.pypirc** (For publishing):
```ini
[distutils]
index-servers = 
    nexus-hosted
    nexus-snapshots

[nexus-hosted]
repository = http://nexus.company.com:8081/repository/pypi-hosted-company/
username = your-username
password = your-password

[nexus-snapshots]
repository = http://nexus.company.com:8081/repository/pypi-hosted-snapshots/
username = your-username  
password = your-password
```

### 2. Python Project Setup

#### **setup.py**:
```python
from setuptools import setup, find_packages

setup(
    name="company-utils",
    version="1.0.0",
    description="Company utility library",
    long_description=open("README.md").read(),
    long_description_content_type="text/markdown",
    author="Company Development Team",
    author_email="dev-team@company.com",
    url="https://github.com/company/company-utils",
    packages=find_packages(),
    classifiers=[
        "Development Status :: 4 - Beta",
        "Intended Audience :: Developers",
        "License :: OSI Approved :: MIT License",
        "Programming Language :: Python :: 3",
        "Programming Language :: Python :: 3.8",
        "Programming Language :: Python :: 3.9",
        "Programming Language :: Python :: 3.10",
    ],
    python_requires=">=3.8",
    install_requires=[
        "requests>=2.25.0",
        "click>=8.0.0",
        "pydantic>=1.8.0",
    ],
    extras_require={
        "dev": [
            "pytest>=6.0.0",
            "black>=21.0.0", 
            "flake8>=3.9.0",
        ],
    },
    entry_points={
        "console_scripts": [
            "company-cli=company_utils.cli:main",
        ],
    },
)
```

#### **requirements.txt**:
```
# Production dependencies
requests>=2.25.0
click>=8.0.0
pydantic>=1.8.0

# Development dependencies (install with pip install -r requirements-dev.txt)
pytest>=6.0.0
black>=21.0.0
flake8>=3.9.0
mypy>=0.812
```

### 3. Python Commands for Nexus

```bash
# Install packages from Nexus
pip install requests

# Install from specific index
pip install --index-url http://nexus.company.com:8081/repository/pypi-group/simple/ requests

# Install company package
pip install company-utils

# Install with trusted host
pip install --trusted-host nexus.company.com company-utils

# Build package
python setup.py sdist bdist_wheel

# Upload to Nexus using twine
twine upload --repository nexus-hosted dist/*

# Upload to specific repository
twine upload --repository-url http://nexus.company.com:8081/repository/pypi-hosted-company/ dist/*

# Search for packages (if search endpoint is enabled)
pip search company-utils --index http://nexus.company.com:8081/repository/pypi-group/
```

---

## CI/CD Pipeline Examples

### 1. Jenkins Pipeline (Declarative)

#### **Jenkinsfile**:
```groovy
pipeline {
    agent any
    
    environment {
        NEXUS_URL = 'http://nexus.company.com:8081'
        NEXUS_CREDENTIAL_ID = 'nexus-credentials'
        DOCKER_REGISTRY = 'nexus.company.com:8082'
        DOCKER_REPO = 'nexus.company.com:8083'
        IMAGE_NAME = 'myapp'
    }
    
    tools {
        maven 'Maven-3.8.6'
        jdk 'JDK-11'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile -s settings.xml'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test -s settings.xml'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                sh 'mvn package -DskipTests -s settings.xml'
            }
        }
        
        stage('Sonar Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar -s settings.xml'
                }
            }
        }
        
        stage('Deploy to Nexus') {
            when {
                anyOf {
                    branch 'develop'
                    branch 'main'
                }
            }
            steps {
                script {
                    def mvnArgs = "-DskipTests -s settings.xml"
                    
                    if (env.BRANCH_NAME == 'develop') {
                        sh "mvn deploy ${mvnArgs}"
                    } else if (env.BRANCH_NAME == 'main') {
                        sh "mvn deploy ${mvnArgs} -P release"
                    }
                }
            }
        }
        
        stage('Docker Build') {
            steps {
                script {
                    def imageTag = "${env.BUILD_NUMBER}"
                    def image = docker.build("${IMAGE_NAME}:${imageTag}")
                    
                    // Tag for Nexus
                    image.tag("${DOCKER_REPO}/${IMAGE_NAME}:${imageTag}")
                    image.tag("${DOCKER_REPO}/${IMAGE_NAME}:latest")
                }
            }
        }
        
        stage('Docker Push') {
            steps {
                script {
                    docker.withRegistry("http://${DOCKER_REPO}", NEXUS_CREDENTIAL_ID) {
                        def image = docker.image("${DOCKER_REPO}/${IMAGE_NAME}:${env.BUILD_NUMBER}")
                        image.push()
                        image.push("latest")
                    }
                }
            }
        }
        
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                script {
                    // Deploy to development environment
                    sh """
                        kubectl set image deployment/${IMAGE_NAME} \
                            ${IMAGE_NAME}=${DOCKER_REPO}/${IMAGE_NAME}:${env.BUILD_NUMBER} \
                            --namespace=development
                    """
                }
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        success {
            emailext(
                subject: "SUCCESS: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Build completed successfully. Artifacts deployed to Nexus.",
                to: "${env.CHANGE_AUTHOR_EMAIL}"
            )
        }
        failure {
            emailext(
                subject: "FAILED: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Build failed. Please check the logs.",
                to: "${env.CHANGE_AUTHOR_EMAIL}"
            )
        }
    }
}
```

### 2. GitHub Actions Workflow

#### **.github/workflows/ci-cd.yml**:
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  NEXUS_URL: http://nexus.company.com:8081
  DOCKER_REGISTRY: nexus.company.com:8082
  DOCKER_REPO: nexus.company.com:8083
  IMAGE_NAME: myapp

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'
        
    - name: Cache Maven dependencies
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
        restore-keys: ${{ runner.os }}-m2
        
    - name: Run tests
      run: mvn clean test -s .github/settings.xml
      env:
        NEXUS_USERNAME: ${{ secrets.NEXUS_USERNAME }}
        NEXUS_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
        
    - name: Build application
      run: mvn clean package -DskipTests -s .github/settings.xml
      env:
        NEXUS_USERNAME: ${{ secrets.NEXUS_USERNAME }}
        NEXUS_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
        
    - name: Deploy to Nexus
      if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
      run: mvn deploy -DskipTests -s .github/settings.xml
      env:
        NEXUS_USERNAME: ${{ secrets.NEXUS_USERNAME }}
        NEXUS_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
        
    - name: Login to Docker Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ env.DOCKER_REGISTRY }}
        username: ${{ secrets.NEXUS_USERNAME }}
        password: ${{ secrets.NEXUS_PASSWORD }}
        
    - name: Build and push Docker image
      uses: docker/build-push-action@v3
      with:
        context: .
        push: true
        tags: |
          ${{ env.DOCKER_REPO }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          ${{ env.DOCKER_REPO }}/${{ env.IMAGE_NAME }}:latest
```

### 3. GitLab CI/CD Pipeline

#### **.gitlab-ci.yml**:
```yaml
stages:
  - build
  - test
  - package
  - deploy

variables:
  NEXUS_URL: "http://nexus.company.com:8081"
  DOCKER_REGISTRY: "nexus.company.com:8082"
  DOCKER_REPO: "nexus.company.com:8083"
  IMAGE_NAME: "myapp"
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"

cache:
  paths:
    - .m2/repository/

before_script:
  - echo "Setting up build environment"

build:
  stage: build
  image: nexus.company.com:8082/maven:3.8.6-openjdk-11
  script:
    - mvn clean compile -s ci/settings.xml
  artifacts:
    paths:
      - target/
    expire_in: 1 hour

test:
  stage: test
  image: nexus.company.com:8082/maven:3.8.6-openjdk-11
  script:
    - mvn test -s ci/settings.xml
  artifacts:
    reports:
      junit:
        - target/surefire-reports/TEST-*.xml
    paths:
      - target/site/jacoco/
    expire_in: 1 week

package:
  stage: package
  image: nexus.company.com:8082/maven:3.8.6-openjdk-11
  script:
    - mvn package -DskipTests -s ci/settings.xml
  artifacts:
    paths:
      - target/*.jar
    expire_in: 1 week

deploy-snapshots:
  stage: deploy
  image: nexus.company.com:8082/maven:3.8.6-openjdk-11
  script:
    - mvn deploy -DskipTests -s ci/settings.xml
  only:
    - develop

deploy-releases:
  stage: deploy
  image: nexus.company.com:8082/maven:3.8.6-openjdk-11
  script:
    - mvn deploy -DskipTests -s ci/settings.xml -P release
  only:
    - main

docker-build:
  stage: deploy
  image: docker:20.10.16
  services:
    - docker:20.10.16-dind
  before_script:
    - echo $NEXUS_PASSWORD | docker login $DOCKER_REGISTRY -u $NEXUS_USERNAME --password-stdin
  script:
    - docker build -t $IMAGE_NAME:$CI_COMMIT_SHA .
    - docker tag $IMAGE_NAME:$CI_COMMIT_SHA $DOCKER_REPO/$IMAGE_NAME:$CI_COMMIT_SHA
    - docker tag $IMAGE_NAME:$CI_COMMIT_SHA $DOCKER_REPO/$IMAGE_NAME:latest
    - docker push $DOCKER_REPO/$IMAGE_NAME:$CI_COMMIT_SHA
    - docker push $DOCKER_REPO/$IMAGE_NAME:latest
  only:
    - main
    - develop
```

---

## API Automation Scripts

### 1. PowerShell Scripts for Nexus Management

#### **Create-Repository.ps1**:
```powershell
param(
    [Parameter(Mandatory=$true)]
    [string]$NexusUrl,
    
    [Parameter(Mandatory=$true)]
    [string]$Username,
    
    [Parameter(Mandatory=$true)]
    [string]$Password,
    
    [Parameter(Mandatory=$true)]
    [string]$RepositoryName,
    
    [Parameter(Mandatory=$true)]
    [ValidateSet("maven2", "npm", "docker", "pypi", "raw")]
    [string]$Format,
    
    [Parameter(Mandatory=$true)]
    [ValidateSet("proxy", "hosted", "group")]
    [string]$Type,
    
    [string]$RemoteUrl = $null,
    [string[]]$GroupMembers = @()
)

# Create base64 encoded credentials
$credentials = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${Username}:${Password}"))

# Headers
$headers = @{
    "Authorization" = "Basic $credentials"
    "Content-Type" = "application/json"
}

# Build repository configuration based on type
switch ($Type) {
    "proxy" {
        if (-not $RemoteUrl) {
            throw "RemoteUrl is required for proxy repositories"
        }
        
        $body = @{
            name = $RepositoryName
            online = $true
            storage = @{
                blobStoreName = "default"
                strictContentTypeValidation = $true
            }
            proxy = @{
                remoteUrl = $RemoteUrl
                contentMaxAge = 1440
                metadataMaxAge = 1440
            }
            negativeCache = @{
                enabled = $true
                timeToLive = 1440
            }
            httpClient = @{
                blocked = $false
                autoBlock = $true
            }
        } | ConvertTo-Json -Depth 10
    }
    
    "hosted" {
        $body = @{
            name = $RepositoryName
            online = $true
            storage = @{
                blobStoreName = "default"
                strictContentTypeValidation = $true
                writePolicy = "allow_once"
            }
        }
        
        if ($Format -eq "maven2") {
            $body.maven = @{
                versionPolicy = "release"
                layoutPolicy = "strict"
            }
        }
        
        $body = $body | ConvertTo-Json -Depth 10
    }
    
    "group" {
        if ($GroupMembers.Count -eq 0) {
            throw "GroupMembers is required for group repositories"
        }
        
        $body = @{
            name = $RepositoryName
            online = $true
            storage = @{
                blobStoreName = "default"
                strictContentTypeValidation = $true
            }
            group = @{
                memberNames = $GroupMembers
            }
        } | ConvertTo-Json -Depth 10
    }
}

# API endpoint
$url = "$NexusUrl/service/rest/v1/repositories/$Format/$Type"

try {
    $response = Invoke-RestMethod -Uri $url -Method Post -Headers $headers -Body $body
    Write-Host "Repository '$RepositoryName' created successfully" -ForegroundColor Green
    return $response
}
catch {
    Write-Error "Failed to create repository: $($_.Exception.Message)"
    Write-Error "Response: $($_.ErrorDetails.Message)"
}
```

#### **Backup-Nexus.ps1**:
```powershell
param(
    [Parameter(Mandatory=$true)]
    [string]$NexusDataPath,
    
    [Parameter(Mandatory=$true)] 
    [string]$BackupPath,
    
    [string]$ServiceName = "nexus"
)

$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
$backupFolder = Join-Path $BackupPath "nexus-backup-$timestamp"

Write-Host "Starting Nexus backup at $(Get-Date)" -ForegroundColor Green

# Create backup directory
New-Item -ItemType Directory -Path $backupFolder -Force | Out-Null

# Stop Nexus service
Write-Host "Stopping Nexus service..." -ForegroundColor Yellow
Stop-Service $ServiceName -ErrorAction SilentlyContinue
Start-Sleep -Seconds 10

try {
    # Backup data directory
    Write-Host "Backing up Nexus data..." -ForegroundColor Yellow
    Copy-Item -Path $NexusDataPath -Destination (Join-Path $backupFolder "nexus-data") -Recurse -Force
    
    # Create backup manifest
    $manifest = @{
        timestamp = $timestamp
        nexusDataPath = $NexusDataPath
        backupPath = $backupFolder
        version = "1.0"
    } | ConvertTo-Json -Depth 2
    
    $manifest | Out-File -FilePath (Join-Path $backupFolder "backup-manifest.json")
    
    # Compress backup
    Write-Host "Compressing backup..." -ForegroundColor Yellow
    Compress-Archive -Path "$backupFolder\*" -DestinationPath "$backupFolder.zip" -Force
    
    # Remove uncompressed backup
    Remove-Item -Path $backupFolder -Recurse -Force
    
    Write-Host "Backup completed successfully: $backupFolder.zip" -ForegroundColor Green
}
catch {
    Write-Error "Backup failed: $($_.Exception.Message)"
}
finally {
    # Start Nexus service
    Write-Host "Starting Nexus service..." -ForegroundColor Yellow
    Start-Service $ServiceName
    Write-Host "Nexus backup process completed at $(Get-Date)" -ForegroundColor Green
}
```

### 2. Python Scripts for Nexus Automation

#### **nexus_manager.py**:
```python
import requests
import json
import sys
from typing import Dict, List, Optional
from requests.auth import HTTPBasicAuth

class NexusManager:
    def __init__(self, base_url: str, username: str, password: str):
        self.base_url = base_url.rstrip('/')
        self.auth = HTTPBasicAuth(username, password)
        self.session = requests.Session()
        self.session.auth = self.auth
        
    def create_proxy_repository(self, name: str, format_type: str, remote_url: str, 
                              blob_store: str = "default") -> bool:
        """Create a proxy repository"""
        url = f"{self.base_url}/service/rest/v1/repositories/{format_type}/proxy"
        
        data = {
            "name": name,
            "online": True,
            "storage": {
                "blobStoreName": blob_store,
                "strictContentTypeValidation": True
            },
            "proxy": {
                "remoteUrl": remote_url,
                "contentMaxAge": 1440,
                "metadataMaxAge": 1440
            },
            "negativeCache": {
                "enabled": True,
                "timeToLive": 1440
            },
            "httpClient": {
                "blocked": False,
                "autoBlock": True
            }
        }
        
        try:
            response = self.session.post(url, json=data)
            response.raise_for_status()
            print(f"Proxy repository '{name}' created successfully")
            return True
        except requests.exceptions.RequestException as e:
            print(f"Failed to create proxy repository '{name}': {e}")
            return False
    
    def create_hosted_repository(self, name: str, format_type: str, 
                               blob_store: str = "default", 
                               write_policy: str = "allow_once") -> bool:
        """Create a hosted repository"""
        url = f"{self.base_url}/service/rest/v1/repositories/{format_type}/hosted"
        
        data = {
            "name": name,
            "online": True,
            "storage": {
                "blobStoreName": blob_store,
                "strictContentTypeValidation": True,
                "writePolicy": write_policy
            }
        }
        
        # Add format-specific configuration
        if format_type == "maven2":
            data["maven"] = {
                "versionPolicy": "release",
                "layoutPolicy": "strict"
            }
        
        try:
            response = self.session.post(url, json=data)
            response.raise_for_status()
            print(f"Hosted repository '{name}' created successfully")
            return True
        except requests.exceptions.RequestException as e:
            print(f"Failed to create hosted repository '{name}': {e}")
            return False
    
    def create_group_repository(self, name: str, format_type: str, 
                              members: List[str], 
                              blob_store: str = "default") -> bool:
        """Create a group repository"""
        url = f"{self.base_url}/service/rest/v1/repositories/{format_type}/group"
        
        data = {
            "name": name,
            "online": True,
            "storage": {
                "blobStoreName": blob_store,
                "strictContentTypeValidation": True
            },
            "group": {
                "memberNames": members
            }
        }
        
        try:
            response = self.session.post(url, json=data)
            response.raise_for_status()
            print(f"Group repository '{name}' created successfully")
            return True
        except requests.exceptions.RequestException as e:
            print(f"Failed to create group repository '{name}': {e}")
            return False
    
    def list_repositories(self) -> List[Dict]:
        """List all repositories"""
        url = f"{self.base_url}/service/rest/v1/repositories"
        
        try:
            response = self.session.get(url)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            print(f"Failed to list repositories: {e}")
            return []
    
    def get_repository_status(self) -> Dict:
        """Get overall repository status"""
        repositories = self.list_repositories()
        
        status = {
            "total_repositories": len(repositories),
            "online_repositories": 0,
            "offline_repositories": 0,
            "by_type": {},
            "by_format": {}
        }
        
        for repo in repositories:
            # Count online/offline
            if repo.get("online", False):
                status["online_repositories"] += 1
            else:
                status["offline_repositories"] += 1
            
            # Count by type
            repo_type = repo.get("type", "unknown")
            status["by_type"][repo_type] = status["by_type"].get(repo_type, 0) + 1
            
            # Count by format
            repo_format = repo.get("format", "unknown")
            status["by_format"][repo_format] = status["by_format"].get(repo_format, 0) + 1
        
        return status

def main():
    # Configuration
    NEXUS_URL = "http://nexus.company.com:8081"
    USERNAME = "admin"
    PASSWORD = "admin123"
    
    # Initialize Nexus manager
    nexus = NexusManager(NEXUS_URL, USERNAME, PASSWORD)
    
    # Create repositories for a typical setup
    repositories_config = [
        # Maven repositories
        {"name": "maven-central-proxy", "type": "proxy", "format": "maven2", 
         "remote_url": "https://repo1.maven.org/maven2/"},
        {"name": "maven-hosted-releases", "type": "hosted", "format": "maven2"},
        {"name": "maven-hosted-snapshots", "type": "hosted", "format": "maven2"},
        
        # npm repositories  
        {"name": "npm-registry-proxy", "type": "proxy", "format": "npm",
         "remote_url": "https://registry.npmjs.org/"},
        {"name": "npm-hosted-company", "type": "hosted", "format": "npm"},
        
        # Docker repositories
        {"name": "docker-hub-proxy", "type": "proxy", "format": "docker",
         "remote_url": "https://registry-1.docker.io/"},
        {"name": "docker-hosted-company", "type": "hosted", "format": "docker"},
    ]
    
    # Create repositories
    for config in repositories_config:
        if config["type"] == "proxy":
            nexus.create_proxy_repository(
                config["name"], 
                config["format"], 
                config["remote_url"]
            )
        elif config["type"] == "hosted":
            nexus.create_hosted_repository(
                config["name"], 
                config["format"]
            )
    
    # Create group repositories
    group_configs = [
        {"name": "maven-group", "format": "maven2", 
         "members": ["maven-hosted-releases", "maven-hosted-snapshots", "maven-central-proxy"]},
        {"name": "npm-group", "format": "npm",
         "members": ["npm-hosted-company", "npm-registry-proxy"]},
        {"name": "docker-group", "format": "docker",
         "members": ["docker-hosted-company", "docker-hub-proxy"]},
    ]
    
    for config in group_configs:
        nexus.create_group_repository(
            config["name"],
            config["format"], 
            config["members"]
        )
    
    # Display status
    status = nexus.get_repository_status()
    print("\nRepository Status:")
    print(json.dumps(status, indent=2))

if __name__ == "__main__":
    main()
```

These practical examples provide you with ready-to-use configurations and scripts that you can adapt to your specific organizational needs!