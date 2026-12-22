# 12-Week Cybersecurity & DevSecOps Learning Roadmap

## Overview

This roadmap is designed to develop practical skills in Cybersecurity, Ethical Hacking, Cloud Security and DevSecOps.

The learning journey is divided into four phases, progressing from cybersecurity fundamentals to implementing security practices in CI/CD pipelines.

**Duration:** 12 Weeks  
**Focus Areas:** Cybersecurity, Ethical Hacking, Cloud Security, DevSecOps  
**Learning Approach:** Theory + Hands-on Labs + Practical Projects

---

# Phase 1 – Cybersecurity Fundamentals

**Duration:** Weeks 1–3

**Objective:** Understand core networking and Linux security concepts before moving into ethical hacking tools and techniques.

### Week 1: Networking Security

- TCP/IP Fundamentals
- OSI Model and TCP/IP Model
- IP Addressing and Subnetting
- TCP and UDP
- Common Network Ports and Protocols
- DNS Architecture and Resolution
- HTTP and HTTPS
- Network Security Fundamentals
- Common Network Attacks
- Network Traffic Analysis

**Hands-on Practice:**
- Analyze TCP and UDP connections.
- Identify commonly used network ports.
- Perform DNS lookups.
- Understand network traffic using Wireshark.

### Week 2: Linux Security

- Linux Filesystem and Permissions
- User and Group Management
- File Ownership and Access Control
- Linux Process Management
- SSH Configuration and Security
- Firewall Configuration using firewalld
- SELinux Fundamentals
- Linux Security Hardening
- Log Monitoring and Analysis
- Linux Security Best Practices

**Hands-on Practice:**
- Create users and groups.
- Configure file permissions.
- Secure SSH access.
- Configure firewall rules.
- Enable and configure SELinux.
- Analyze authentication logs.

### Week 3: Reconnaissance and Network Assessment

- Introduction to Ethical Hacking
- Passive and Active Reconnaissance
- Information Gathering
- Network Discovery
- Port Scanning
- Service and Version Detection
- OS Fingerprinting
- Introduction to Nmap
- Introduction to Wireshark
- Vulnerability Assessment Fundamentals

**Tools:**
- Nmap
- Wireshark
- Whois
- Nslookup
- Dig
- Greenbone/OpenVAS

**Hands-on Practice:**
- Perform reconnaissance on authorized lab systems.
- Discover hosts and open ports.
- Identify running services.
- Analyze captured network packets.
- Perform a basic vulnerability assessment.

### Phase 1 Deliverables

1. Network Reconnaissance Lab
2. Linux Server Hardening Lab

---

# Phase 2 – Ethical Hacking and Web Security

**Duration:** Weeks 4–6

**Objective:** Understand web application vulnerabilities, authentication mechanisms and practical security testing techniques.

### Week 4: Web Fundamentals and Burp Suite

- HTTP and HTTPS Fundamentals
- HTTP Request and Response
- HTTP Methods and Status Codes
- Cookies and Sessions
- Authentication and Authorization
- Session Management
- Introduction to Burp Suite
- Proxy and Intercepting Requests
- Web Application Testing Fundamentals

**Hands-on Practice:**
- Analyze HTTP requests and responses.
- Inspect cookies and session information.
- Intercept requests using Burp Suite.
- Understand authentication workflows.
- Identify common security misconfigurations.

### Week 5: OWASP Top 10 and Web Vulnerabilities

- Introduction to OWASP
- OWASP Top 10
- Broken Access Control
- Cryptographic Failures
- Injection Vulnerabilities
- SQL Injection
- Cross-Site Scripting (XSS)
- Security Misconfiguration
- Authentication Failures
- Server-Side Request Forgery (SSRF)
- Vulnerable and Outdated Components

**Tools:**
- Burp Suite Community
- OWASP ZAP
- OWASP Juice Shop
- SQLmap (controlled labs)

**Hands-on Practice:**
- Deploy OWASP Juice Shop locally.
- Understand SQL Injection vulnerabilities.
- Explore reflected and stored XSS.
- Identify broken access control.
- Document vulnerabilities and remediation.

### Week 6: Vulnerability Scanning and Remediation

- Vulnerability Assessment Methodology
- Vulnerability Identification
- CVE and CVSS
- Automated Vulnerability Scanning
- Web Application Security Testing
- Vulnerability Prioritization
- Risk Assessment
- Security Findings Documentation
- Vulnerability Remediation
- Security Assessment Reporting

**Tools:**
- Greenbone/OpenVAS
- Nikto
- OWASP ZAP
- Nmap

**Hands-on Practice:**
- Scan authorized lab applications.
- Identify security vulnerabilities.
- Understand CVSS scores.
- Prioritize security findings.
- Prepare vulnerability assessment reports.
- Apply remediation techniques.

### Phase 2 Deliverable

**Web Application Security Assessment Project**

Project should include:

- Application deployment.
- Security testing methodology.
- Vulnerability identification.
- Evidence and screenshots.
- Risk assessment.
- Remediation recommendations.
- Final security assessment report.

---

# Phase 3 – Cloud and Infrastructure Security

**Duration:** Weeks 7–9

**Objective:** Learn how to secure cloud infrastructure, container environments and Kubernetes workloads.

### Week 7: AWS Cloud Security

- Introduction to Cloud Security
- Shared Responsibility Model
- AWS IAM Fundamentals
- IAM Users, Groups and Roles
- IAM Policies and Permissions
- Least Privilege Principle
- Multi-Factor Authentication
- Amazon S3 Security
- S3 Bucket Policies
- S3 Public Access Prevention
- VPC Security
- Security Groups and Network ACLs
- AWS CloudTrail
- AWS Security Monitoring

**Tools:**
- AWS IAM
- AWS CloudTrail
- AWS IAM Access Analyzer
- Prowler

**Hands-on Practice:**
- Create IAM users, groups and roles.
- Configure least-privilege policies.
- Enable MFA.
- Secure S3 buckets.
- Configure Security Groups.
- Review CloudTrail events.
- Perform a basic AWS security audit.

### Week 8: Docker and Container Security

- Container Security Fundamentals
- Docker Architecture
- Docker Images and Containers
- Container Attack Surface
- Dockerfile Security Best Practices
- Image Vulnerability Scanning
- Container Runtime Security
- Non-Root Container Execution
- Docker Secrets
- Container Network Security
- Container Image Hardening
- Software Bill of Materials (SBOM)

**Tools:**
- Docker
- Trivy
- Docker Scout
- Hadolint

**Hands-on Practice:**
- Build Docker images.
- Scan images using Trivy.
- Identify vulnerable dependencies.
- Run containers as non-root users.
- Implement secure Dockerfile practices.
- Generate an SBOM.

### Week 9: Kubernetes Security

- Kubernetes Architecture
- Kubernetes Security Fundamentals
- Kubernetes API Server Security
- Role-Based Access Control (RBAC)
- Service Accounts
- Kubernetes Secrets
- Network Policies
- Pod Security Standards
- Container Security in Kubernetes
- Image Security
- Kubernetes Audit Logging
- Kubernetes Security Best Practices

**Tools:**
- Kubernetes
- kubectl
- Trivy
- Kubescape
- kube-bench

**Hands-on Practice:**
- Configure Kubernetes RBAC.
- Create roles and role bindings.
- Configure Network Policies.
- Secure Kubernetes workloads.
- Scan container images.
- Perform a Kubernetes security assessment.

### Phase 3 Deliverable

**AWS and Kubernetes Security Audit Project**

Project should include:

- AWS IAM security assessment.
- S3 security configuration.
- VPC and Security Group assessment.
- Docker image vulnerability scanning.
- Kubernetes RBAC configuration.
- Network Policy implementation.
- Security findings and remediation report.

---

# Phase 4 – DevSecOps

**Duration:** Weeks 10–12

**Objective:** Integrate security practices into the software development lifecycle and automate security testing through CI/CD pipelines.

### Week 10: DevSecOps Fundamentals and Security Testing

- Introduction to DevSecOps
- DevSecOps vs DevOps
- Secure Software Development Lifecycle (SSDLC)
- Shift-Left Security
- Static Application Security Testing (SAST)
- Dynamic Application Security Testing (DAST)
- Software Composition Analysis (SCA)
- Dependency Vulnerability Scanning
- Secret Detection
- Infrastructure as Code (IaC) Security
- Security Gates
- Security Testing Automation

**Tools:**
- SonarQube
- Semgrep
- OWASP ZAP
- Trivy
- Gitleaks
- Checkov

**Hands-on Practice:**
- Perform static code analysis.
- Scan application dependencies.
- Identify exposed secrets.
- Scan Infrastructure as Code files.
- Perform basic DAST testing.
- Understand security quality gates.

### Week 11: Jenkins Security Pipeline Integration

- Jenkins Security Fundamentals
- Jenkins Authentication and Authorization
- Credentials Management
- Secure Jenkins Configuration
- CI/CD Pipeline Security
- SAST Integration
- SCA Integration
- Secret Scanning Integration
- Docker Image Scanning
- Vulnerability-Based Build Failures
- Security Gates in Jenkins
- Secure Artifact Management

**Tools:**
- Jenkins
- SonarQube
- Trivy
- Gitleaks
- Docker
- GitHub

**Hands-on Practice:**
- Create a Jenkins CI/CD pipeline.
- Integrate SonarQube.
- Integrate Gitleaks.
- Scan dependencies.
- Integrate Trivy image scanning.
- Configure pipeline failure for critical security findings.
- Secure Jenkins credentials.

### Week 12: Complete DevSecOps Project

**Project: End-to-End Secure CI/CD Pipeline**

Implement a complete CI/CD pipeline with automated security checks.

**Project Architecture:**

1. Developer pushes application code to GitHub.
2. Jenkins triggers the CI/CD pipeline.
3. SonarQube performs static code analysis.
4. Gitleaks scans for exposed secrets.
5. Dependency scanning identifies vulnerable packages.
6. Trivy scans Docker images.
7. Security gates evaluate scan results.
8. Docker builds the application image.
9. Application deploys to Kubernetes.
10. Security verification is performed after deployment.

**Technology Stack:**

- Git
- GitHub
- Jenkins
- Maven
- SonarQube
- Gitleaks
- Trivy
- Docker
- Kubernetes
- Terraform (optional)

### Phase 4 Deliverable

**End-to-End DevSecOps Pipeline Project**

Expected outcomes:

- Automated security testing.
- Secure CI/CD pipeline.
- Static code analysis.
- Dependency vulnerability detection.
- Secret detection.
- Container image scanning.
- Kubernetes deployment.
- Security gate implementation.
- Complete project documentation.

---

# Final Learning Outcomes

After completing this 12-week roadmap, the learner should be able to:

1. Understand networking and Linux security fundamentals.
2. Perform authorized network reconnaissance.
3. Understand ethical hacking methodologies.
4. Identify common web application vulnerabilities.
5. Perform vulnerability assessments and document findings.
6. Implement AWS cloud security best practices.
7. Secure Docker containers and Kubernetes workloads.
8. Understand SAST, DAST, SCA and secret scanning.
9. Integrate security tools into Jenkins pipelines.
10. Build and demonstrate an end-to-end DevSecOps pipeline.

---

# GitHub Portfolio Deliverables

| Phase | Project |
|---|---|
| Phase 1 | Network Reconnaissance and Linux Hardening |
| Phase 2 | Web Application Security Assessment |
| Phase 3 | AWS and Kubernetes Security Audit |
| Phase 4 | End-to-End DevSecOps Pipeline |

## Learning Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [TryHackMe](https://tryhackme.com/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [Docker Security](https://docs.docker.com/engine/security/)
- [Kubernetes Security](https://kubernetes.io/docs/concepts/security/)
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)

---

## Security Disclaimer

All hands-on exercises must be performed only on systems, networks and applications that you own or have explicit authorization to test.

This repository is maintained for educational purposes, ethical hacking practice, defensive security and DevSecOps implementation.

---

**Learning Approach:**

Learn → Understand → Practice → Identify → Secure → Automate → Document
