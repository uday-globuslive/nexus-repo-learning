# Security and Access Control - Complete Guide

## Understanding Nexus Security Model

Security in Nexus is built on four key concepts that work together:

### 1. **Users** 👤
- Individual accounts (developers, CI/CD systems, admins)
- Each user has credentials (username/password or token)
- Can be local Nexus users or external (LDAP/Active Directory)

### 2. **Roles** 👥  
- Collections of permissions
- Assigned to users to grant capabilities
- Think of roles as "job descriptions" with specific permissions

### 3. **Privileges** 🔑
- Granular permissions (read, write, delete, admin)
- Applied to specific repositories or formats
- The actual "what can you do" permissions

### 4. **Realms** 🌐
- Authentication sources (Local, LDAP, Active Directory)
- Determine where user credentials are validated

## Default Security Setup

When you first install Nexus, it comes with:

### Default Users:
```
admin    → Full administrator access (password: admin123)  
anonymous → Read-only access to public repositories
```

### Default Roles:
```
nx-admin      → Complete system administration
nx-anonymous  → Basic read access to public repos
nx-developer  → Standard developer permissions
```

**🚨 CRITICAL**: Change the admin password immediately after installation!

## Building a Real-World Security Model

Let's design security for a typical software company:

### Step 1: Define User Types

```
User Categories:
├── Administrators    → Full Nexus management
├── DevOps Engineers  → Deploy and configure  
├── Senior Developers → Read/write to all repos
├── Junior Developers → Read most, write to specific repos
├── QA Team          → Read access for testing
├── Build Systems    → Automated deployment access
└── External Users   → Limited read access to public APIs
```

### Step 2: Create Custom Roles

#### **Role: company-admin**
```
Permissions:
├── nx:*                    → All Nexus permissions
├── nx:repository-admin-*   → Manage all repositories  
├── nx:security-*          → Manage users and roles
└── nx:settings-*          → System configuration
```

#### **Role: devops-engineer** 
```
Permissions:
├── nx:repository-admin-*     → Create/configure repositories
├── nx:repository-view-*-*-*  → View all repositories
├── nx:blobstores-*          → Manage blob stores
├── nx:cleanup-*             → Configure cleanup policies
└── nx:tasks-*               → Manage maintenance tasks
```

#### **Role: senior-developer**
```
Permissions:  
├── nx:repository-view-*-*-browse    → Browse all repositories
├── nx:repository-view-*-*-read      → Read from all repositories
├── nx:repository-view-maven-*-*     → Full Maven access
├── nx:repository-view-npm-*-*       → Full npm access
├── nx:repository-view-docker-*-*    → Full Docker access
└── nx:repository-admin-maven-hosted-snapshots → Upload snapshots
```

#### **Role: junior-developer**
```
Permissions:
├── nx:repository-view-*-*-browse     → Browse repositories
├── nx:repository-view-*-*-read       → Read from repositories  
├── nx:repository-view-maven-maven-group-* → Access Maven group
├── nx:repository-view-npm-npm-group-*     → Access npm group
└── nx:repository-admin-maven-hosted-team-* → Upload to team repo only
```

#### **Role: qa-team**
```
Permissions:
├── nx:repository-view-*-*-browse     → Browse repositories
├── nx:repository-view-*-*-read       → Read from repositories
├── nx:repository-view-maven-maven-releases-* → Access release artifacts
└── nx:repository-view-docker-docker-releases-* → Pull release images
```

#### **Role: build-system**
```
Permissions:
├── nx:repository-view-*-*-read           → Read all repositories
├── nx:repository-admin-*-hosted-*        → Upload to hosted repos
├── nx:repository-admin-docker-hosted-*   → Push Docker images  
└── nx:apikey-*                          → Generate API keys
```

## Implementing Repository-Level Security

### Scenario: Multi-Team Organization

```
Repository Structure with Security:

Public Repositories (All developers read):
├── maven-proxy-central     → Role: company-developer (read)
├── npm-proxy-registry      → Role: company-developer (read)
└── docker-proxy-hub        → Role: company-developer (read)

Team-Specific Hosted Repos:
├── maven-hosted-frontend   → Role: frontend-team (read/write)
├── maven-hosted-backend    → Role: backend-team (read/write)  
├── npm-hosted-frontend     → Role: frontend-team (read/write)
└── docker-hosted-backend   → Role: backend-team (read/write)

Release Repositories (Restricted write):
├── maven-hosted-releases   → Role: release-manager (write)
├── docker-hosted-releases  → Role: release-manager (write)
└── npm-hosted-releases     → Role: release-manager (write)

Admin Repositories (Admin only):
├── maven-hosted-security   → Role: security-admin (all)
└── docker-hosted-base      → Role: infra-admin (all)
```

### Creating Repository-Specific Roles

#### **Frontend Team Role**:
```bash
# Permissions for frontend-team role
nx:repository-view-*-*-browse
nx:repository-view-*-*-read
nx:repository-admin-maven-hosted-frontend-*
nx:repository-admin-npm-hosted-frontend-*  
nx:repository-view-docker-docker-proxy-*
```

#### **Backend Team Role**:
```bash
# Permissions for backend-team role  
nx:repository-view-*-*-browse
nx:repository-view-*-*-read
nx:repository-admin-maven-hosted-backend-*
nx:repository-admin-docker-hosted-backend-*
```

## External Authentication Integration

### LDAP/Active Directory Setup

**Benefits**:
- ✅ Single sign-on (SSO)
- ✅ Centralized user management  
- ✅ Automatic role assignment based on AD groups
- ✅ Password policy enforcement

**Configuration Example**:
```json
{
  "name": "company-ldap",
  "protocol": "ldap",  
  "useTrustStore": false,
  "host": "ldap.company.com",
  "port": 389,
  "searchBase": "dc=company,dc=com",
  "authScheme": "simple",
  "authUsername": "cn=nexus,ou=services,dc=company,dc=com",
  "connectionTimeoutSeconds": 30,
  "connectionRetryDelaySeconds": 300,
  "maxIncidentsCount": 3,
  "userBaseDn": "ou=users",
  "userSubtree": true,
  "userObjectClass": "inetOrgPerson",
  "userLdapFilter": "(memberOf=cn=developers,ou=groups,dc=company,dc=com)",
  "userIdAttribute": "uid",
  "userRealNameAttribute": "cn",
  "userEmailAddressAttribute": "mail"
}
```

**Group Mapping**:
```
LDAP Group                    → Nexus Role
cn=nexus-admins              → company-admin
cn=devops-engineers          → devops-engineer  
cn=senior-developers         → senior-developer
cn=frontend-team             → frontend-team
cn=backend-team              → backend-team
cn=qa-team                   → qa-team
```

## API Token Management

### Why Use API Tokens?
- 🔐 **Security**: No password storage in scripts
- 📊 **Tracking**: Monitor API usage per token
- ⏰ **Expiration**: Time-limited access
- 🚫 **Revocation**: Instant token cancellation

### Token Types:

#### **User Tokens** (for individual developers):
```bash
# Generate user token
curl -u username:password -X POST \
  'http://nexus:8081/service/rest/v1/security/user-tokens' \
  -H 'Content-Type: application/json' \
  -d '{"name": "my-dev-token"}'
```

#### **System Tokens** (for CI/CD):
```bash
# Use in CI/CD pipelines
docker login nexus.company.com:8082 -u username -p ${NEXUS_TOKEN}

# Maven deployment
mvn deploy -Dnexus.username=username -Dnexus.password=${NEXUS_TOKEN}
```

## Security Best Practices

### 1. **Principle of Least Privilege**
```
✅ DO: Grant minimum required permissions
❌ DON'T: Give admin access to regular developers

Example:
├── Junior Dev → Read-only + upload to team repo only
├── Senior Dev → Read-only + upload to multiple repos  
├── Tech Lead  → Read/write + repository configuration
└── Admin     → Full access
```

### 2. **Repository Isolation**
```
✅ DO: Separate repositories by team/project/environment
❌ DON'T: Use one big repository for everything

Team Isolation:
├── maven-hosted-team-alpha   → Only team-alpha can write
├── maven-hosted-team-beta    → Only team-beta can write
└── maven-hosted-shared       → All teams can read, leads can write
```

### 3. **Environment Separation**
```
✅ DO: Different repositories for different environments
❌ DON'T: Mix dev/staging/prod artifacts

Environment Setup:
├── maven-hosted-dev         → Development artifacts
├── maven-hosted-staging     → Staging-ready artifacts
├── maven-hosted-production  → Production-only artifacts
```

### 4. **Audit and Monitoring**
```bash
# Enable audit logging
echo "nexus.security.audit.enabled=true" >> nexus.properties

# Monitor key events:
├── Login attempts (successful/failed)
├── Repository access patterns
├── Artifact upload/download activity  
├── Configuration changes
└── User/role modifications
```

### 5. **Regular Security Reviews**
```
Monthly Security Checklist:
□ Review user accounts (remove inactive users)
□ Audit role assignments (verify permissions)
□ Check failed login attempts
□ Review API token usage
□ Update repository access patterns
□ Validate LDAP group mappings
```

## Common Security Scenarios

### Scenario 1: Contractor Access
```
Requirements:
- Temporary access (3 months)
- Limited to specific project repository
- No admin privileges
- Audit trail required

Solution:
├── Create time-limited user account
├── Assign project-specific role  
├── Use API tokens (revocable)
├── Enable audit logging
└── Schedule access review
```

### Scenario 2: CI/CD Pipeline Security
```
Requirements:  
- Automated deployment access
- No human credentials in scripts
- Minimal required permissions
- Secure token storage

Solution:
├── Create dedicated CI/CD user
├── Generate system API token
├── Store token in secure vault (HashiCorp Vault, Azure KeyVault)
├── Grant only required repository permissions
└── Regular token rotation
```

### Scenario 3: Cross-Team Dependencies
```
Problem: Team A needs Team B's private libraries

Solution:
├── Create shared-dependencies repository
├── Team B publishes approved versions to shared repo
├── Team A gets read access to shared repo only  
├── Use group repositories to simplify access
└── Implement approval workflow for shared artifacts
```

## Troubleshooting Security Issues

### Common Problems:

#### **"Insufficient permissions" errors**:
```bash
# Check user's effective permissions
curl -u admin:password \
  'http://nexus:8081/service/rest/v1/security/users/username/effective-permissions'

# Verify role assignments  
curl -u admin:password \
  'http://nexus:8081/service/rest/v1/security/users/username'
```

#### **LDAP authentication failures**:
```bash
# Test LDAP connection
curl -u admin:password -X POST \
  'http://nexus:8081/service/rest/v1/security/realms/ldap/test-connection' \
  -H 'Content-Type: application/json' \
  -d '{"ldapServerId": "company-ldap"}'
```

#### **Token authentication issues**:
```bash
# Verify token is active
curl -u username:token \
  'http://nexus:8081/service/rest/v1/security/user-tokens'
```

This comprehensive security model ensures your Nexus instance is properly protected while enabling productive development workflows!