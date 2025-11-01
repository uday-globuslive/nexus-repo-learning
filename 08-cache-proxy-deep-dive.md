# Cache/Proxy Repositories - Deep Dive with Examples

## Understanding Cache/Proxy Repository Behavior

### What Are Cache/Proxy Repositories?

Cache/proxy repositories act as a **smart intermediary** between your developers and external package repositories. Think of them as a local warehouse that automatically orders and stores items when first requested.

### How They Work - Step by Step

```
Developer Request Flow:

1. Developer runs: npm install lodash
2. Nexus checks: "Do I have lodash cached locally?"
3. If YES → Serves from local cache (instant)
4. If NO → Downloads from npmjs.com, caches it, then serves to developer
5. Future requests → Always served from cache (fast!)
```

## Practical Testing Examples

### Example 1: Maven Central Proxy (Java)

#### **Setup Maven Proxy Repository**:
1. **Create Repository in Nexus**:
   - Repository Type: `maven2 (proxy)`
   - Name: `maven-central-proxy`
   - Remote Storage: `https://repo1.maven.org/maven2/`
   - Blob Store: `default`

2. **Configure Your Maven settings.xml**:
```xml
<settings>
  <mirrors>
    <mirror>
      <id>nexus-central</id>
      <mirrorOf>central</mirrorOf>
      <url>http://localhost:8081/repository/maven-central-proxy/</url>
    </mirror>
  </mirrors>
</settings>
```

#### **Test the Cache Behavior**:

**First Request (Cache Miss)**:
```bash
# Clean your local Maven repository first
rm -rf ~/.m2/repository/org/springframework/spring-core

# Run Maven with debug to see download activity
mvn dependency:get -Dartifact=org.springframework:spring-core:5.3.21 -X

# You'll see logs like:
# Downloading from nexus-central: http://localhost:8081/repository/maven-central-proxy/org/springframework/spring-core/5.3.21/spring-core-5.3.21.jar
# Downloaded from nexus-central: http://localhost:8081/repository/maven-central-proxy/org/springframework/spring-core/5.3.21/spring-core-5.3.21.jar (1.5 MB at 2.1 MB/s)
```

**Subsequent Requests (Cache Hit)**:
```bash
# Clean local repo again to force remote fetch
rm -rf ~/.m2/repository/org/springframework/spring-core

# Run same command - notice the speed difference!
mvn dependency:get -Dartifact=org.springframework:spring-core:5.3.21 -X

# Now it's instant because Nexus serves from cache
```

#### **Verify Cache Contents in Nexus**:
1. Go to Nexus Web UI → Browse → maven-central-proxy
2. Navigate to: `org/springframework/spring-core/5.3.21/`
3. You'll see the cached files with timestamps

### Example 2: npm Registry Proxy (Node.js)

#### **Setup npm Proxy Repository**:
```javascript
// Create via Nexus API
const axios = require('axios');

const createNpmProxy = async () => {
  const config = {
    name: 'npm-registry-proxy',
    online: true,
    storage: {
      blobStoreName: 'default',
      strictContentTypeValidation: true
    },
    proxy: {
      remoteUrl: 'https://registry.npmjs.org/',
      contentMaxAge: 1440,
      metadataMaxAge: 1440
    },
    negativeCache: {
      enabled: true,
      timeToLive: 1440
    },
    httpClient: {
      blocked: false,
      autoBlock: true
    }
  };

  try {
    const response = await axios.post(
      'http://localhost:8081/service/rest/v1/repositories/npm/proxy',
      config,
      {
        auth: { username: 'admin', password: 'admin123' },
        headers: { 'Content-Type': 'application/json' }
      }
    );
    console.log('npm proxy repository created successfully');
  } catch (error) {
    console.error('Failed to create repository:', error.response.data);
  }
};

createNpmProxy();
```

#### **Test npm Cache Behavior**:

**Configure npm to use Nexus**:
```bash
# Set npm registry to point to Nexus
npm config set registry http://localhost:8081/repository/npm-registry-proxy/

# Verify configuration
npm config get registry
```

**First Request (Cache Miss)**:
```bash
# Clear npm cache and node_modules
npm cache clean --force
rm -rf node_modules package-lock.json

# Install a package and time it
time npm install lodash@4.17.21

# You'll see:
# npm http fetch GET 200 http://localhost:8081/repository/npm-registry-proxy/lodash 1234ms (cache miss)
```

**Monitor Nexus Logs**:
```bash
# Watch Nexus logs to see proxy activity
tail -f /opt/sonatype-work/nexus3/log/nexus.log | grep -i "proxy\|download"

# You'll see entries like:
# Proxying GET /lodash/-/lodash-4.17.21.tgz to https://registry.npmjs.org/lodash/-/lodash-4.17.21.tgz
```

**Subsequent Requests (Cache Hit)**:
```bash
# Clear local cache again
npm cache clean --force
rm -rf node_modules package-lock.json

# Install same package - much faster now!
time npm install lodash@4.17.21

# Now served from Nexus cache instantly
```

### Example 3: Docker Hub Proxy

#### **Setup Docker Proxy Repository**:
```bash
# Create Docker proxy via REST API
curl -u admin:admin123 -X POST \
  'http://localhost:8081/service/rest/v1/repositories/docker/proxy' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "docker-hub-proxy",
    "online": true,
    "storage": {
      "blobStoreName": "default",
      "strictContentTypeValidation": true
    },
    "proxy": {
      "remoteUrl": "https://registry-1.docker.io",
      "contentMaxAge": 1440,
      "metadataMaxAge": 1440
    },
    "docker": {
      "httpPort": 8082,
      "httpsPort": null,
      "forceBasicAuth": true,
      "v1Enabled": false
    },
    "dockerProxy": {
      "indexType": "HUB"
    }
  }'
```

#### **Test Docker Cache Behavior**:

**Configure Docker to use Nexus**:
```json
// /etc/docker/daemon.json (Linux) or Docker Desktop settings (Windows)
{
  "registry-mirrors": ["http://localhost:8082"],
  "insecure-registries": ["localhost:8082"]
}
```

**First Pull (Cache Miss)**:
```bash
# Remove any existing images
docker rmi nginx:alpine

# Pull through Nexus proxy - first time
time docker pull localhost:8082/nginx:alpine

# Monitor in Nexus logs - you'll see proxy activity
```

**Subsequent Pulls (Cache Hit)**:
```bash
# Remove local image again
docker rmi nginx:alpine localhost:8082/nginx:alpine

# Pull again - much faster from cache
time docker pull localhost:8082/nginx:alpine
```

## Security Validation and Code Signing

### 1. Repository Source Validation

#### **Nexus Repository Health Checks**:
```groovy
// Groovy script to validate proxy repository sources
import org.sonatype.nexus.repository.manager.RepositoryManager
import org.sonatype.nexus.repository.Repository
import org.sonatype.nexus.repository.httpclient.HttpClientFacet

def repositoryManager = container.lookup(RepositoryManager.class)
def results = []

repositoryManager.browse().each { repository ->
    if (repository.type.value == 'proxy') {
        def httpClientFacet = repository.facet(HttpClientFacet.class)
        def config = repository.configuration
        def proxyConfig = config.attributes('proxy')
        def remoteUrl = proxyConfig.get('remoteUrl')
        
        // Validate SSL certificate and connection
        try {
            def connection = new URL(remoteUrl).openConnection()
            connection.connectTimeout = 5000
            connection.readTimeout = 5000
            connection.connect()
            
            results << [
                repository: repository.name,
                remoteUrl: remoteUrl,
                status: 'VALID',
                sslValid: connection.url.protocol == 'https',
                responseCode: connection.responseCode
            ]
            
        } catch (Exception e) {
            results << [
                repository: repository.name, 
                remoteUrl: remoteUrl,
                status: 'INVALID',
                error: e.message
            ]
        }
    }
}

// Display results
results.each { result ->
    println "Repository: ${result.repository}"
    println "  Remote URL: ${result.remoteUrl}"
    println "  Status: ${result.status}"
    if (result.sslValid != null) {
        println "  SSL: ${result.sslValid ? 'Valid HTTPS' : 'Insecure HTTP'}"
    }
    if (result.error) {
        println "  Error: ${result.error}"
    }
    println ""
}

return "Repository validation completed"
```

### 2. Artifact Signature Verification

#### **Maven GPG Signature Verification**:
```xml
<!-- In your pom.xml or settings.xml -->
<profile>
  <id>verify-signatures</id>
  <activation>
    <activeByDefault>true</activeByDefault>
  </activation>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-gpg-plugin</artifactId>
        <version>3.0.1</version>
        <executions>
          <execution>
            <id>verify-signatures</id>
            <phase>validate</phase>
            <goals>
              <goal>verify</goal>
            </goals>
          </execution>
        </executions>
        <configuration>
          <verifySignatures>true</verifySignatures>
          <failOnMissingSignature>true</failOnMissingSignature>
        </configuration>
      </plugin>
    </plugins>
  </build>
</profile>
```

#### **npm Package Signature Verification**:
```bash
# Enable npm signature verification
npm config set audit-level moderate
npm config set fund false

# Install with signature verification
npm install --audit --audit-level=high lodash

# Check package integrity
npm audit

# Verify package signatures (if available)
npm view lodash dist.integrity
```

### 3. Automated Security Scanning

#### **Nexus IQ Integration** (Commercial):
```groovy
// Groovy script for security scanning
import org.sonatype.nexus.repository.storage.StorageFacet
import org.sonatype.nexus.repository.storage.Query

def scanRepository = { repositoryName ->
    def repository = repository.repositoryManager.get(repositoryName)
    def storageFacet = repository.facet(StorageFacet.class)
    def tx = storageFacet.txSupplier().get()
    
    try {
        tx.begin()
        
        def components = tx.findComponents(Query.builder().build(), [repository])
        def securityIssues = []
        
        components.each { component ->
            // Simulate security scan (integrate with actual scanner)
            def vulnerabilities = checkVulnerabilities(component)
            if (vulnerabilities.size() > 0) {
                securityIssues << [
                    component: "${component.namespace()}:${component.name()}:${component.version()}",
                    vulnerabilities: vulnerabilities
                ]
            }
        }
        
        tx.commit()
        return securityIssues
        
    } finally {
        tx.close()
    }
}

def checkVulnerabilities = { component ->
    // Integration point for vulnerability databases
    // CVE, NVD, Snyk, WhiteSource, etc.
    return [] // Placeholder
}

// Scan all proxy repositories
def repositoryManager = container.lookup('org.sonatype.nexus.repository.manager.RepositoryManager')
repositoryManager.browse().each { repository ->
    if (repository.type.value == 'proxy') {
        println "Scanning ${repository.name} for security issues..."
        def issues = scanRepository(repository.name)
        if (issues.size() > 0) {
            println "⚠️ Security issues found in ${repository.name}:"
            issues.each { issue ->
                println "  ${issue.component}: ${issue.vulnerabilities.size()} vulnerabilities"
            }
        } else {
            println "✅ No security issues found in ${repository.name}"
        }
    }
}
```

### 4. Content Trust and Validation

#### **Docker Content Trust**:
```bash
# Enable Docker Content Trust
export DOCKER_CONTENT_TRUST=1

# Pull with signature verification
docker pull localhost:8082/nginx:alpine

# This will fail if image isn't signed
# Error: remote trust data does not exist for localhost:8082/nginx:alpine: notary.docker.io does not have trust data for localhost:8082/nginx:alpine
```

#### **Custom Validation Scripts**:
```powershell
# PowerShell script to validate cached artifacts
param(
    [string]$NexusUrl = "http://localhost:8081",
    [string]$Username = "admin",
    [string]$Password = "admin123",
    [string]$RepositoryName = "maven-central-proxy"
)

$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${Username}:${Password}"))
$headers = @{
    "Authorization" = "Basic $base64Auth"
}

# Get repository components
$components = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/components?repository=$RepositoryName" -Headers $headers

$validationResults = @()

foreach ($component in $components.items) {
    $result = @{
        name = $component.name
        version = $component.version
        format = $component.format
        checksumValid = $false
        signatureValid = $false
        sourceValid = $false
    }
    
    # Validate checksums
    foreach ($asset in $component.assets) {
        if ($asset.checksum) {
            # Download and verify checksum
            try {
                $content = Invoke-WebRequest -Uri $asset.downloadUrl -Headers $headers
                $actualChecksum = (Get-FileHash -InputStream ([System.IO.MemoryStream]::new($content.Content)) -Algorithm SHA1).Hash.ToLower()
                
                if ($actualChecksum -eq $asset.checksum.sha1.ToLower()) {
                    $result.checksumValid = $true
                }
            } catch {
                Write-Warning "Failed to validate checksum for $($asset.path)"
            }
        }
    }
    
    # Check if component exists in original source
    $originalUrl = "https://repo1.maven.org/maven2/$($component.group.Replace('.', '/'))/$($component.name)/$($component.version)/"
    try {
        $sourceResponse = Invoke-WebRequest -Uri $originalUrl -Method Head
        if ($sourceResponse.StatusCode -eq 200) {
            $result.sourceValid = $true
        }
    } catch {
        Write-Warning "Could not verify source for $($component.name):$($component.version)"
    }
    
    $validationResults += $result
}

# Display validation report
Write-Host "Validation Report for Repository: $RepositoryName" -ForegroundColor Cyan
Write-Host "================================================"

$valid = $validationResults | Where-Object { $_.checksumValid -and $_.sourceValid }
$invalid = $validationResults | Where-Object { -not $_.checksumValid -or -not $_.sourceValid }

Write-Host "✅ Valid artifacts: $($valid.Count)" -ForegroundColor Green
Write-Host "❌ Invalid artifacts: $($invalid.Count)" -ForegroundColor Red

if ($invalid.Count -gt 0) {
    Write-Host "`nInvalid Artifacts:" -ForegroundColor Red
    $invalid | ForEach-Object {
        Write-Host "  $($_.name):$($_.version)" -ForegroundColor Yellow
        Write-Host "    Checksum Valid: $($_.checksumValid)"
        Write-Host "    Source Valid: $($_.sourceValid)"
    }
}
```

## Best Practices for Cache Repository Security

### 1. Repository URL Validation
```bash
# Whitelist of trusted repositories
TRUSTED_REPOS=(
    "https://repo1.maven.org/maven2/"
    "https://registry.npmjs.org/"
    "https://registry-1.docker.io"
    "https://pypi.org/simple/"
)

# Validate proxy repository URLs
validate_repo_url() {
    local repo_url=$1
    for trusted in "${TRUSTED_REPOS[@]}"; do
        if [[ "$repo_url" == "$trusted" ]]; then
            return 0
        fi
    done
    return 1
}
```

### 2. Certificate Pinning
```json
{
  "name": "secure-maven-proxy",
  "proxy": {
    "remoteUrl": "https://repo1.maven.org/maven2/",
    "contentMaxAge": 1440
  },
  "httpclient": {
    "connection": {
      "useTrustStore": true,
      "sslCertificateValidation": true
    }
  }
}
```

### 3. Regular Security Audits
```bash
#!/bin/bash
# Daily security audit script for proxy repositories

NEXUS_URL="http://localhost:8081"
AUTH="admin:admin123"

echo "=== Daily Proxy Repository Security Audit ==="
echo "Date: $(date)"

# Check for suspicious download patterns
curl -s -u $AUTH "$NEXUS_URL/service/rest/v1/search/assets" | \
jq -r '.items[] | select(.downloadCount > 1000) | "\(.path) - \(.downloadCount) downloads"'

# Verify repository configurations
curl -s -u $AUTH "$NEXUS_URL/service/rest/v1/repositories" | \
jq -r '.[] | select(.type == "proxy") | "\(.name): \(.url)"'

# Check for failed proxy attempts
grep -i "proxy.*failed\|proxy.*error" /opt/sonatype-work/nexus3/log/nexus.log | tail -20
```

This comprehensive guide shows you exactly how proxy repositories work, how to test them, and how to ensure they're secure and legitimate!
