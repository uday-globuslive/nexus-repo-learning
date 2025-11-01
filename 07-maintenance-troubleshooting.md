# Maintenance and Troubleshooting Guide

## Regular Maintenance Tasks

### Daily Maintenance

#### 1. Health Monitoring
```powershell
# Check Nexus service status
Get-Service nexus

# Check system health via API
$headers = @{
    "Authorization" = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("admin:password"))
}

try {
    $health = Invoke-RestMethod -Uri "http://localhost:8081/service/rest/v1/status" -Headers $headers
    Write-Host "Nexus Status: $($health.healthy)" -ForegroundColor $(if($health.healthy) {"Green"} else {"Red"})
} catch {
    Write-Host "Nexus is not responding" -ForegroundColor Red
}

# Check disk space
Get-WmiObject -Class Win32_LogicalDisk | Where-Object {$_.DriveType -eq 3} | 
    Select-Object DeviceID, @{Name="Size(GB)";Expression={[math]::Round($_.Size/1GB,2)}}, 
    @{Name="FreeSpace(GB)";Expression={[math]::Round($_.FreeSpace/1GB,2)}}, 
    @{Name="PercentFree";Expression={[math]::Round(($_.FreeSpace/$_.Size)*100,2)}}
```

#### 2. Log Review
```powershell
# Check recent error logs (Windows)
Get-Content "C:\ProgramData\nexus3\log\nexus.log" | Select-String "ERROR|WARN" | Select -Last 20

# Monitor JVM performance
Get-Content "C:\ProgramData\nexus3\log\jvm.log" | Select-String "OutOfMemoryError|GC" | Select -Last 10
```

### Weekly Maintenance

#### 1. Repository Health Check
```bash
#!/bin/bash
# Repository health check script

NEXUS_URL="http://localhost:8081"
AUTH="admin:password"

echo "=== Repository Health Check $(date) ==="

# Get all repositories
repositories=$(curl -s -u $AUTH "$NEXUS_URL/service/rest/v1/repositories" | jq -r '.[].name')

for repo in $repositories; do
    echo "Checking repository: $repo"
    
    # Get repository info
    repo_info=$(curl -s -u $AUTH "$NEXUS_URL/service/rest/v1/repositories/$repo")
    online=$(echo $repo_info | jq -r '.online')
    
    if [ "$online" = "true" ]; then
        echo "  Status: ✅ Online"
    else
        echo "  Status: ❌ Offline"
    fi
    
    # Check storage usage
    storage_info=$(curl -s -u $AUTH "$NEXUS_URL/service/rest/v1/repositories/$repo/health-check")
    echo "  Health: $(echo $storage_info | jq -r '.status // "Unknown"')"
    echo ""
done
```

#### 2. Performance Monitoring
```groovy
// Groovy script to monitor repository performance
import org.sonatype.nexus.repository.storage.StorageFacet
import org.sonatype.nexus.blobstore.api.BlobStoreManager

def repositoryManager = container.lookup('org.sonatype.nexus.repository.manager.RepositoryManager')
def blobStoreManager = container.lookup(BlobStoreManager.class.name)

def report = []

repositoryManager.browse().each { repository ->
    def storageFacet = repository.facet(StorageFacet)
    def blobStore = blobStoreManager.get(storageFacet.blobStoreName)
    
    def metrics = blobStore.metrics
    def repositoryInfo = [
        name: repository.name,
        format: repository.format.value,
        type: repository.type.value,
        blobStore: storageFacet.blobStoreName,
        totalSizeBytes: metrics.totalSize,
        blobCount: metrics.blobCount,
        availableSpaceBytes: metrics.availableSpace
    ]
    
    report << repositoryInfo
}

// Convert to readable format
report.each { repo ->
    def totalSizeGB = Math.round(repo.totalSizeBytes / (1024 * 1024 * 1024) * 100) / 100
    def availableSpaceGB = Math.round(repo.availableSpaceBytes / (1024 * 1024 * 1024) * 100) / 100
    
    println "Repository: ${repo.name}"
    println "  Format: ${repo.format} | Type: ${repo.type}"
    println "  Size: ${totalSizeGB} GB | Blobs: ${repo.blobCount}"
    println "  Available: ${availableSpaceGB} GB"
    println "  Blob Store: ${repo.blobStore}"
    println ""
}

return "Performance report generated successfully"
```

### Monthly Maintenance

#### 1. Cleanup Policies Review
```json
{
  "name": "monthly-cleanup-review",
  "description": "Monthly cleanup policy for old artifacts",
  "format": "ALL_FORMATS",
  "criteria": {
    "lastBlobUpdated": 90,
    "lastDownloaded": 180,
    "isPrerelease": true
  },
  "retain": {
    "count": 5,
    "days": 30
  }
}
```

#### 2. Database Maintenance (H2)
```sql
-- Connect to H2 database and run maintenance
-- Location: nexus-data/db/nexus.mv.db

-- Analyze and optimize tables
ANALYZE;

-- Check database integrity
CHECK TABLE ASSET;
CHECK TABLE COMPONENT;
CHECK TABLE REPOSITORY;

-- Compact database (reduces file size)
SHUTDOWN COMPACT;
```

#### 3. Backup Verification
```powershell
# Backup verification script
param(
    [string]$BackupPath = "C:\Backups\Nexus"
)

$backups = Get-ChildItem -Path $BackupPath -Filter "nexus-backup-*.zip" | Sort-Object CreationTime -Descending

Write-Host "=== Backup Verification Report ===" -ForegroundColor Cyan
Write-Host "Total backups found: $($backups.Count)"

foreach ($backup in $backups | Select-Object -First 5) {
    $age = (Get-Date) - $backup.CreationTime
    $sizeGB = [Math]::Round($backup.Length / 1GB, 2)
    
    Write-Host "Backup: $($backup.Name)" -ForegroundColor Green
    Write-Host "  Age: $($age.Days) days, $($age.Hours) hours"
    Write-Host "  Size: $sizeGB GB"
    Write-Host "  Created: $($backup.CreationTime)"
    
    # Test backup integrity (basic check)
    try {
        Add-Type -AssemblyName System.IO.Compression.FileSystem
        $zip = [System.IO.Compression.ZipFile]::OpenRead($backup.FullName)
        $entries = $zip.Entries.Count
        $zip.Dispose()
        Write-Host "  Integrity: ✅ OK ($entries files)" -ForegroundColor Green
    } catch {
        Write-Host "  Integrity: ❌ CORRUPTED" -ForegroundColor Red
    }
    Write-Host ""
}
```

## Automated Cleanup Strategies

### 1. Cleanup Policies Configuration

#### **Maven Repository Cleanup**:
```json
{
  "name": "maven-cleanup-policy",
  "description": "Cleanup old Maven snapshots and unused releases",
  "format": "maven2",
  "criteria": {
    "lastBlobUpdated": 30,
    "lastDownloaded": 90,
    "isPrerelease": true,
    "regex": ".*-SNAPSHOT.*"
  },
  "retain": {
    "count": 10,
    "days": 7
  }
}
```

#### **Docker Image Cleanup**:
```json
{
  "name": "docker-cleanup-policy", 
  "description": "Cleanup old Docker images and unused layers",
  "format": "docker",
  "criteria": {
    "lastBlobUpdated": 60,
    "lastDownloaded": 120
  },
  "retain": {
    "count": 5,
    "days": 30
  }
}
```

#### **npm Package Cleanup**:
```json
{
  "name": "npm-cleanup-policy",
  "description": "Cleanup old npm packages",
  "format": "npm", 
  "criteria": {
    "lastBlobUpdated": 180,
    "lastDownloaded": 365
  },
  "retain": {
    "count": 3,
    "days": 90
  }
}
```

### 2. Automated Cleanup Script
```powershell
# Automated cleanup execution script
param(
    [string]$NexusUrl = "http://localhost:8081",
    [string]$Username = "admin",
    [string]$Password = "admin123"
)

$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${Username}:${Password}"))
$headers = @{
    "Authorization" = "Basic $base64Auth"
    "Content-Type" = "application/json"
}

Write-Host "Starting automated cleanup process..." -ForegroundColor Green

# Get all cleanup policies
try {
    $policies = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/cleanup-policies" -Headers $headers
    Write-Host "Found $($policies.Count) cleanup policies"
} catch {
    Write-Error "Failed to retrieve cleanup policies: $($_.Exception.Message)"
    exit 1
}

# Execute cleanup for each policy
foreach ($policy in $policies) {
    Write-Host "Executing cleanup policy: $($policy.name)" -ForegroundColor Yellow
    
    try {
        # Start cleanup task
        $taskBody = @{
            typeId = "repository.cleanup"
            name = "Automated cleanup - $($policy.name)"
            attributes = @{
                repositoryName = "*"
                policyName = $policy.name
            }
        } | ConvertTo-Json -Depth 3
        
        $task = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/tasks" -Method Post -Headers $headers -Body $taskBody
        Write-Host "  Cleanup task started: $($task.id)"
        
        # Monitor task progress
        do {
            Start-Sleep -Seconds 10
            $taskStatus = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/tasks/$($task.id)" -Headers $headers
            Write-Host "  Task status: $($taskStatus.currentState)"
        } while ($taskStatus.currentState -eq "RUNNING")
        
        if ($taskStatus.lastRunResult -eq "SUCCESS") {
            Write-Host "  ✅ Cleanup completed successfully" -ForegroundColor Green
        } else {
            Write-Host "  ❌ Cleanup failed: $($taskStatus.lastRunResult)" -ForegroundColor Red
        }
        
    } catch {
        Write-Error "Failed to execute cleanup policy '$($policy.name)': $($_.Exception.Message)"
    }
}

Write-Host "Automated cleanup process completed" -ForegroundColor Green
```

## Monitoring and Alerting

### 1. System Metrics Collection

#### **PowerShell Monitoring Script**:
```powershell
# Comprehensive Nexus monitoring script
param(
    [string]$NexusUrl = "http://localhost:8081",
    [string]$Username = "admin", 
    [string]$Password = "admin123",
    [string]$OutputPath = "C:\Monitoring\nexus-metrics.json"
)

$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("${Username}:${Password}"))
$headers = @{
    "Authorization" = "Basic $base64Auth"
}

$timestamp = Get-Date -Format "yyyy-MM-ddTHH:mm:ss.fffZ"
$metrics = @{
    timestamp = $timestamp
    system = @{}
    repositories = @{}
    blobStores = @{}
    tasks = @{}
}

# System health
try {
    $status = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/status" -Headers $headers
    $metrics.system.healthy = $status.healthy
    $metrics.system.version = $status.version
} catch {
    $metrics.system.healthy = $false
    $metrics.system.error = $_.Exception.Message
}

# System info
try {
    $sysInfo = Invoke-RestMethod -Uri "$NexusUrl/service/rest/atlas/system-information" -Headers $headers
    $metrics.system.nodeId = $sysInfo.'nexus-node'.nodeId
    $metrics.system.version = $sysInfo.'nexus-status'.version
    $metrics.system.edition = $sysInfo.'nexus-status'.edition
} catch {
    Write-Warning "Could not retrieve system information"
}

# Repository metrics
try {
    $repositories = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/repositories" -Headers $headers
    
    foreach ($repo in $repositories) {
        $metrics.repositories[$repo.name] = @{
            format = $repo.format
            type = $repo.type
            online = $repo.online
            url = $repo.url
        }
    }
    
    $metrics.system.totalRepositories = $repositories.Count
    $metrics.system.onlineRepositories = ($repositories | Where-Object {$_.online}).Count
} catch {
    Write-Warning "Could not retrieve repository information"
}

# Blob store metrics  
try {
    $blobStores = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/blobstores" -Headers $headers
    
    foreach ($blobStore in $blobStores) {
        $metrics.blobStores[$blobStore.name] = @{
            type = $blobStore.type
            totalSizeBytes = $blobStore.totalSizeInBytes
            blobCount = $blobStore.blobCount
            availableSpaceBytes = $blobStore.availableSpaceInBytes
            unlimited = $blobStore.softQuota.limit -eq -1
        }
    }
} catch {
    Write-Warning "Could not retrieve blob store information"
}

# Task status
try {
    $tasks = Invoke-RestMethod -Uri "$NexusUrl/service/rest/v1/tasks" -Headers $headers
    
    $taskSummary = @{
        total = $tasks.Count
        running = ($tasks | Where-Object {$_.currentState -eq "RUNNING"}).Count
        waiting = ($tasks | Where-Object {$_.currentState -eq "WAITING"}).Count
        failed = ($tasks | Where-Object {$_.lastRunResult -eq "FAILURE"}).Count
    }
    
    $metrics.tasks = $taskSummary
} catch {
    Write-Warning "Could not retrieve task information"
}

# JVM metrics (if available)
try {
    $jvmMetrics = Invoke-RestMethod -Uri "$NexusUrl/service/metrics/jvm" -Headers $headers
    $metrics.system.jvm = $jvmMetrics
} catch {
    Write-Warning "Could not retrieve JVM metrics"
}

# Save metrics
$metricsJson = $metrics | ConvertTo-Json -Depth 10
$metricsJson | Out-File -FilePath $OutputPath -Encoding UTF8

Write-Host "Metrics collected and saved to: $OutputPath"

# Check for alerts
$alerts = @()

# Check system health
if (-not $metrics.system.healthy) {
    $alerts += "CRITICAL: Nexus system is not healthy"
}

# Check disk space (blob stores)
foreach ($blobStore in $metrics.blobStores.GetEnumerator()) {
    if ($blobStore.Value.availableSpaceBytes -lt 5GB) {
        $availableGB = [Math]::Round($blobStore.Value.availableSpaceBytes / 1GB, 2)
        $alerts += "WARNING: Blob store '$($blobStore.Name)' has low disk space: ${availableGB}GB remaining"
    }
}

# Check failed tasks
if ($metrics.tasks.failed -gt 0) {
    $alerts += "WARNING: $($metrics.tasks.failed) tasks have failed"
}

# Check running tasks (too many might indicate issues)
if ($metrics.tasks.running -gt 10) {
    $alerts += "INFO: High number of running tasks: $($metrics.tasks.running)"
}

# Output alerts
if ($alerts.Count -gt 0) {
    Write-Host "ALERTS DETECTED:" -ForegroundColor Red
    foreach ($alert in $alerts) {
        Write-Host "  $alert" -ForegroundColor Yellow
    }
} else {
    Write-Host "No alerts detected" -ForegroundColor Green
}

return $metrics
```

### 2. Prometheus Integration

#### **Nexus Metrics Exporter Script**:
```python
#!/usr/bin/env python3
import requests
import json
import time
from prometheus_client import start_http_server, Gauge, Counter, Info
from requests.auth import HTTPBasicAuth

# Prometheus metrics
nexus_up = Gauge('nexus_up', 'Nexus is up and running')
nexus_repositories_total = Gauge('nexus_repositories_total', 'Total number of repositories')
nexus_repositories_online = Gauge('nexus_repositories_online', 'Number of online repositories')
nexus_blobstore_size_bytes = Gauge('nexus_blobstore_size_bytes', 'Blob store size in bytes', ['blobstore'])
nexus_blobstore_available_bytes = Gauge('nexus_blobstore_available_bytes', 'Available space in blob store', ['blobstore'])
nexus_tasks_running = Gauge('nexus_tasks_running', 'Number of running tasks')
nexus_tasks_failed = Gauge('nexus_tasks_failed', 'Number of failed tasks')

class NexusExporter:
    def __init__(self, nexus_url, username, password):
        self.nexus_url = nexus_url.rstrip('/')
        self.auth = HTTPBasicAuth(username, password)
        self.session = requests.Session()
        self.session.auth = self.auth
        
    def collect_metrics(self):
        try:
            # Check if Nexus is up
            response = self.session.get(f"{self.nexus_url}/service/rest/v1/status")
            if response.status_code == 200:
                nexus_up.set(1)
                status_data = response.json()
                print(f"Nexus is healthy: {status_data.get('healthy', False)}")
            else:
                nexus_up.set(0)
                return
                
        except Exception as e:
            print(f"Failed to connect to Nexus: {e}")
            nexus_up.set(0)
            return
            
        # Repository metrics
        try:
            repos_response = self.session.get(f"{self.nexus_url}/service/rest/v1/repositories")
            if repos_response.status_code == 200:
                repositories = repos_response.json()
                nexus_repositories_total.set(len(repositories))
                online_count = sum(1 for repo in repositories if repo.get('online', False))
                nexus_repositories_online.set(online_count)
        except Exception as e:
            print(f"Failed to collect repository metrics: {e}")
            
        # Blob store metrics
        try:
            blobs_response = self.session.get(f"{self.nexus_url}/service/rest/v1/blobstores")
            if blobs_response.status_code == 200:
                blobstores = blobs_response.json()
                for blobstore in blobstores:
                    name = blobstore['name']
                    nexus_blobstore_size_bytes.labels(blobstore=name).set(
                        blobstore.get('totalSizeInBytes', 0)
                    )
                    nexus_blobstore_available_bytes.labels(blobstore=name).set(
                        blobstore.get('availableSpaceInBytes', 0)
                    )
        except Exception as e:
            print(f"Failed to collect blob store metrics: {e}")
            
        # Task metrics
        try:
            tasks_response = self.session.get(f"{self.nexus_url}/service/rest/v1/tasks")
            if tasks_response.status_code == 200:
                tasks = tasks_response.json()
                running_tasks = sum(1 for task in tasks if task.get('currentState') == 'RUNNING')
                failed_tasks = sum(1 for task in tasks if task.get('lastRunResult') == 'FAILURE')
                
                nexus_tasks_running.set(running_tasks)
                nexus_tasks_failed.set(failed_tasks)
        except Exception as e:
            print(f"Failed to collect task metrics: {e}")

def main():
    # Configuration
    NEXUS_URL = "http://localhost:8081"
    USERNAME = "admin"
    PASSWORD = "admin123"
    METRICS_PORT = 9090
    COLLECT_INTERVAL = 30  # seconds
    
    exporter = NexusExporter(NEXUS_URL, USERNAME, PASSWORD)
    
    # Start Prometheus HTTP server
    start_http_server(METRICS_PORT)
    print(f"Nexus metrics exporter started on port {METRICS_PORT}")
    
    # Collect metrics in a loop
    while True:
        try:
            exporter.collect_metrics()
            print(f"Metrics collected at {time.strftime('%Y-%m-%d %H:%M:%S')}")
        except Exception as e:
            print(f"Error collecting metrics: {e}")
            
        time.sleep(COLLECT_INTERVAL)

if __name__ == "__main__":
    main()
```

## Common Issues and Troubleshooting

### Issue 1: Nexus Won't Start

#### **Symptoms**:
- Service fails to start
- Port 8081 not responding
- Error messages in logs

#### **Diagnostic Steps**:
```powershell
# Check Java installation
java -version

# Check if port is available
netstat -ano | findstr :8081

# Check service status
Get-Service nexus

# Review startup logs
Get-Content "C:\ProgramData\nexus3\log\nexus.log" -Tail 50

# Check JVM logs for memory issues
Get-Content "C:\ProgramData\nexus3\log\jvm.log" -Tail 20
```

#### **Solutions**:

**1. Java Issues**:
```powershell
# Set correct JAVA_HOME
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk-11", "Machine")

# Verify Java version compatibility (Java 8 or 11)
java -version
```

**2. Port Conflicts**:
```powershell
# Find process using port 8081
netstat -ano | findstr :8081

# Kill conflicting process
Stop-Process -Id [PID] -Force

# Or change Nexus port in nexus-default.properties
# application-port=8082
```

**3. Memory Issues**:
```bash
# Edit nexus.vmoptions
-Xms2G
-Xmx4G
-XX:MaxDirectMemorySize=2G
```

### Issue 2: Repository Access Denied

#### **Symptoms**:
- 401/403 errors when accessing repositories
- Authentication failures
- Permission denied messages

#### **Diagnostic Steps**:
```bash
# Test repository access
curl -v -u username:password http://nexus:8081/repository/maven-central/

# Check user permissions via API
curl -u admin:admin123 http://nexus:8081/service/rest/v1/security/users/username

# Verify repository configuration
curl -u admin:admin123 http://nexus:8081/service/rest/v1/repositories/maven-central
```

#### **Solutions**:

**1. Authentication Issues**:
```powershell
# Reset user password
$headers = @{
    "Authorization" = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("admin:admin123"))
    "Content-Type" = "application/json"
}

$body = @{
    password = "newPassword123"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8081/service/rest/v1/security/users/username/change-password" `
    -Method Put -Headers $headers -Body $body
```

**2. Permission Issues**:
```groovy
// Grant repository access via Groovy script
import org.sonatype.nexus.security.user.UserManager
import org.sonatype.nexus.security.role.RoleIdentifier

def userManager = container.lookup(UserManager.class.name)
def user = userManager.getUser('username')

// Add role to user
def roleId = new RoleIdentifier('source', 'repository-read-maven-central')
user.roles.add(roleId)
userManager.updateUser(user)

println "Added repository access for user: ${user.userId}"
```

### Issue 3: Performance Issues

#### **Symptoms**:
- Slow repository access
- High CPU/memory usage
- Timeout errors

#### **Diagnostic Steps**:
```powershell
# Monitor system resources
Get-Process nexus* | Select-Object ProcessName, CPU, WorkingSet, VirtualMemorySize

# Check database performance (H2)
# Connect to H2 console: http://localhost:8081/h2-console
# JDBC URL: jdbc:h2:file:C:/ProgramData/nexus3/db/nexus

# Review slow queries
SELECT * FROM information_schema.sessions WHERE state = 'RUNNING';

# Check blob store I/O
Get-Counter "\PhysicalDisk(*)\Disk Read Bytes/sec"
Get-Counter "\PhysicalDisk(*)\Disk Write Bytes/sec"
```

#### **Solutions**:

**1. JVM Tuning**:
```bash
# Optimize JVM settings in nexus.vmoptions
-Xms8G
-Xmx8G
-XX:MaxDirectMemorySize=4G
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-XX:+UseStringDeduplication
```

**2. Database Migration (H2 to PostgreSQL)**:
```sql
-- Create PostgreSQL database
CREATE DATABASE nexus;
CREATE USER nexus WITH ENCRYPTED PASSWORD 'nexus_password';
GRANT ALL PRIVILEGES ON DATABASE nexus TO nexus;

-- Configure nexus.properties
nexus.datastore.enabled=true
nexus.datastore.nexus.jdbcUrl=jdbc:postgresql://localhost:5432/nexus
nexus.datastore.nexus.username=nexus
nexus.datastore.nexus.password=nexus_password
```

**3. Cleanup and Optimization**:
```groovy
// Cleanup unused assets
import org.sonatype.nexus.repository.storage.StorageFacet
import org.sonatype.nexus.repository.storage.Query

def repositoryManager = container.lookup('org.sonatype.nexus.repository.manager.RepositoryManager')

repositoryManager.browse().each { repository ->
    if (repository.type.value == 'proxy') {
        def storageFacet = repository.facet(StorageFacet)
        def tx = storageFacet.txSupplier().get()
        
        try {
            tx.begin()
            
            // Find assets not downloaded in 90+ days
            def oldAssets = tx.findAssets(Query.builder()
                .where('last_downloaded').lt(new Date() - 90)
                .build(), [repository])
            
            def deletedCount = 0
            oldAssets.each { asset ->
                tx.deleteAsset(asset)
                deletedCount++
            }
            
            tx.commit()
            println "Repository ${repository.name}: Deleted ${deletedCount} old assets"
            
        } finally {
            tx.close()
        }
    }
}
```

### Issue 4: Storage Issues

#### **Symptoms**:
- Disk space warnings
- Upload failures
- Blob store errors

#### **Solutions**:

**1. Cleanup Policies**:
```json
{
  "name": "emergency-cleanup",
  "description": "Emergency cleanup for disk space",
  "format": "ALL_FORMATS",
  "criteria": {
    "lastDownloaded": 30,
    "lastBlobUpdated": 7
  },
  "retain": {
    "count": 1
  }
}
```

**2. Blob Store Migration**:
```groovy
// Move blob store to new location
import org.sonatype.nexus.blobstore.api.BlobStoreManager

def blobStoreManager = container.lookup(BlobStoreManager.class.name)

// Create new blob store
def newBlobStore = blobStoreManager.create('new-location', 'file', [
    'path': '/new/path/blobs'
])

// Note: Actual blob migration requires stopping Nexus and moving files
println "New blob store created: ${newBlobStore.name}"
```

### Issue 5: Docker Registry Issues

#### **Symptoms**:
- Docker push/pull failures
- SSL/TLS errors
- Authentication issues

#### **Solutions**:

**1. Docker Daemon Configuration**:
```json
{
  "insecure-registries": ["nexus.company.com:8082"],
  "registry-mirrors": ["http://nexus.company.com:8082"]
}
```

**2. SSL Certificate Issues**:
```bash
# For self-signed certificates, add to Docker
sudo mkdir -p /etc/docker/certs.d/nexus.company.com:8082
sudo cp nexus.crt /etc/docker/certs.d/nexus.company.com:8082/ca.crt
sudo systemctl restart docker
```

**3. Docker Login Issues**:
```bash
# Clear Docker credentials
rm ~/.docker/config.json

# Login with proper credentials  
docker login nexus.company.com:8082
```

## Emergency Recovery Procedures

### 1. Database Corruption Recovery

```powershell
# Stop Nexus service
Stop-Service nexus

# Backup corrupted database
Copy-Item "C:\ProgramData\nexus3\db" "C:\Backups\corrupted-db-$(Get-Date -Format 'yyyyMMdd')" -Recurse

# Restore from backup
Remove-Item "C:\ProgramData\nexus3\db" -Recurse -Force
Copy-Item "C:\Backups\last-good-backup\nexus-data\db" "C:\ProgramData\nexus3\db" -Recurse

# Start Nexus
Start-Service nexus

# Monitor logs
Get-Content "C:\ProgramData\nexus3\log\nexus.log" -Wait
```

### 2. Complete System Recovery

```powershell
# Emergency recovery script
param(
    [Parameter(Mandatory=$true)]
    [string]$BackupPath,
    
    [string]$NexusDataPath = "C:\ProgramData\nexus3"
)

Write-Host "EMERGENCY RECOVERY: Starting system recovery from backup" -ForegroundColor Red

# Stop all Nexus processes
Stop-Service nexus -Force
Get-Process nexus* | Stop-Process -Force

# Backup current state (in case recovery fails)
$emergencyBackup = "C:\Temp\emergency-backup-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
Copy-Item $NexusDataPath $emergencyBackup -Recurse -Force

# Clear current data
Remove-Item "$NexusDataPath\*" -Recurse -Force

# Extract backup
Expand-Archive -Path $BackupPath -DestinationPath $NexusDataPath -Force

# Fix file permissions
icacls $NexusDataPath /grant "NT SERVICE\nexus:(OI)(CI)F" /T

# Start Nexus
Start-Service nexus

Write-Host "Recovery completed. Monitor logs for any issues." -ForegroundColor Green
Write-Host "Emergency backup of old state saved to: $emergencyBackup" -ForegroundColor Yellow
```

This comprehensive maintenance and troubleshooting guide provides you with the tools and knowledge to keep your Nexus Repository Manager running smoothly and recover from any issues that may arise!