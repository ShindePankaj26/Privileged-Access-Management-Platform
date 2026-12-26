
# SecureVault PAM
### Open-Source Privileged Access Management Simulation

SecureVault PAM is a Python-based Privileged Access Management (PAM) simulation designed to demonstrate how organizations securely manage privileged accounts, control administrative access, protect credentials, automate password rotation, monitor privileged sessions, and maintain security audit trails.

The project uses open-source technologies and is designed as a hands-on cybersecurity lab for learning PAM, IAM, access governance, and privileged account security concepts.

---

## Project Objectives

- Centralize privileged account inventory.
- Implement Role-Based Access Control (RBAC).
- Securely store privileged credentials.
- Simulate automated password rotation.
- Implement privileged access request and approval workflows.
- Monitor privileged account activities.
- Maintain detailed session audit logs.
- Generate security and compliance reports.
- Integrate centralized identity management.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Server | Operating System |
| Python | Backend Programming |
| FastAPI | REST API Development |
| PostgreSQL | Database Management |
| OpenBao | Secrets and Credential Management |
| Samba Active Directory | Identity and Directory Management |
| Docker Engine | Containerization |
| Nginx | Reverse Proxy |
| HTML, CSS, JavaScript | Frontend Development |
| Wazuh | Security Monitoring |

---

## System Architecture

```text
              Administrator / Security Analyst
                            |
                            v
                    Web Dashboard
                            |
                            v
                     Nginx Server
                            |
                            v
                     FastAPI Backend
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
      PostgreSQL          OpenBao          Samba AD
          |                 |                 |
          v                 v                 v
   Account Inventory   Credential Vault   User Identity
          |
          v
   Access Management
          |
          v
   Session Monitoring
          |
          v
     Audit Logging
          |
          v
  Compliance Reporting

        Docker Container Environment
```

---

## Core Modules

### 1. Privileged Account Inventory

- Centralized privileged account management.
- Maintain administrator and service account details.
- Track account ownership and privilege levels.
- Monitor account status and password rotation dates.

### 2. Role-Based Access Control (RBAC)

Implement role-based authorization with different permission levels.

| Role | Permissions |
|---|---|
| PAM Administrator | Manage privileged accounts and users |
| Security Analyst | View accounts and audit logs |
| System Administrator | Request privileged access |
| Auditor | Read-only access to reports |

### 3. Credential Vault Management

- Integrate OpenBao for secure credential storage.
- Store privileged account secrets securely.
- Implement authorized credential retrieval.
- Maintain references between database records and vault secrets.
- Apply access policies to secrets.

### 4. Password Rotation Simulation

- Generate strong random passwords.
- Configure password rotation policies.
- Simulate automated credential rotation.
- Maintain rotation history.
- Identify overdue password rotations.

### 5. Privileged Access Management

- Create privileged access requests.
- Implement approval and rejection workflows.
- Configure time-limited access.
- Track successful and denied access attempts.
- Maintain access history.

### 6. Privileged Session Monitoring

- Generate unique session IDs.
- Record session start and termination events.
- Monitor controlled administrative activities.
- Track user identities and source IP addresses.
- Maintain session audit records.

### 7. Compliance Reporting

Generate reports covering:

- Privileged account inventory.
- Password rotation status.
- Access approval history.
- Failed access attempts.
- Privileged session activities.
- Administrative user permissions.
- Security audit events.

Control mappings will include relevant concepts from:

- ISO/IEC 27001
- NIST SP 800-53
- SOC 2

---

## Project Directory Structure

```text
SecureVault-PAM/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   │
│   ├── routers/
│   │   ├── authentication.py
│   │   ├── accounts.py
│   │   ├── access_requests.py
│   │   ├── password_rotation.py
│   │   ├── sessions.py
│   │   └── compliance.py
│   │
│   ├── services/
│   │   ├── vault_service.py
│   │   ├── ad_service.py
│   │   ├── rbac_service.py
│   │   └── audit_service.py
│   │
│   ├── Dockerfile
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── dashboard.html
│   ├── accounts.html
│   ├── access_requests.html
│   ├── audit_logs.html
│   └── reports.html
│
├── database/
│   └── schema.sql
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## Deployment Environment

The application is designed to run on Ubuntu Server using Docker Engine and Docker Compose.

Planned deployment components:

- Ubuntu Server 22.04 / 24.04
- Docker Engine
- PostgreSQL
- OpenBao
- Samba Active Directory
- FastAPI
- Nginx

---

## Installation and Deployment

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/SecureVault-PAM.git

cd SecureVault-PAM
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Configure your database credentials and vault settings in the `.env` file.

### 3. Build and start containers

```bash
sudo docker compose up -d --build
```

### 4. Check running containers

```bash
sudo docker ps
```

### 5. Access API documentation

```text
http://localhost:8000/docs
```

Note: Deployment instructions will be updated as individual modules and integrations are implemented.

---

## Learning Outcomes

This project is intended to demonstrate practical understanding of:

- Privileged Access Management (PAM)
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Credential Vaulting
- Password Rotation
- Access Request and Approval Workflows
- Session Monitoring
- Security Auditing
- Active Directory Integration
- Linux Administration
- Docker Containerization
- REST API Development
- Security Compliance Concepts

---

## CyberArk Concept Mapping

| SecureVault PAM Module | Related CyberArk Concept |
|---|---|
| Privileged Account Inventory | Account Discovery and Management |
| OpenBao Integration | Digital Vault Concepts |
| Password Rotation | Central Policy Manager (CPM) |
| Session Monitoring | Privileged Session Manager (PSM) |
| RBAC | Access Control |
| Audit Logging | Audit and Compliance |

This is an educational simulation and does not reproduce all features of CyberArk's commercial platform.

---

## Project Status

**Development Status: Initial Development / Planned Implementation**

Modules will be implemented and documented progressively.

- [ ] Ubuntu deployment
- [ ] FastAPI backend
- [ ] PostgreSQL integration
- [ ] Authentication and RBAC
- [ ] Privileged account inventory
- [ ] OpenBao integration
- [ ] Password rotation simulation
- [ ] Access request and approval
- [ ] Session monitoring
- [ ] Samba AD integration
- [ ] Compliance reporting
- [ ] Security testing
- [ ] Final documentation

---

## Disclaimer

SecureVault PAM is an educational cybersecurity project developed for learning and demonstrating Privileged Access Management concepts.

It is not a replacement for enterprise PAM platforms such as CyberArk.

Use only authorized systems and isolated lab environments for testing.

---

## Author

**Pankaj Shinde**

Cybersecurity | Privileged Access Management | IAM | SOC

GitHub: https://github.com/ShindePankaj26

LinkedIn: https://www.linkedin.com/in/pankaj-prakash-shinde-421889352/

---

⭐ If you find this project useful, consider giving the repository a star.
