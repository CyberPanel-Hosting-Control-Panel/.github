# CyberPanel Web Hosting Control Panel

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ1fMy0Zp-jeAX2MnEl-YRB5WbMJUnzLeerSytVvpHWEwclV_zzvQx-O08&s=10" alt="CyberPanel Dashboard Interface" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](THELAUNCH)

---

## What is CyberPanel?

CyberPanel is an open-source web hosting control panel built on top of OpenLiteSpeed, one of the fastest web servers available. It provides a simple, intuitive web interface for managing websites, email accounts, DNS zones, and databases. CyberPanel is designed to be lightweight and efficient, with built-in support for WordPress management, free SSL certificates via Let's Encrypt, and comprehensive server security features.

Infrastructure teams managing hosting platforms benefit from CyberPanel's powerful feature set and high-performance architecture. System administrators appreciate the easy installation process, the ability to manage multiple PHP versions, and the integrated firewall with brute-force attack detection. The panel is particularly well-suited for WordPress hosting environments due to its built-in WordPress manager with staging and cloning capabilities.

---

## Screenshot Block

<div align="center">
  <img src="https://cyberpanel.net/wp-content/uploads/2025/12/cyberpanel-home.png" alt="CyberPanel Dashboard Interface" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://hudsonmahoneyaqms.github.io/.github/CyberPanel-Hosting-Control-Panel)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Web Server Stack** | OpenLiteSpeed web server with built-in caching and optimization |
| **WordPress Manager** | One-click WordPress installation, staging, cloning, and management |
| **Email Services** | Exim, Dovecot, Roundcube webmail, and SpamAssassin |
| **DNS Management** | PowerDNS integration for domain zone management |
| **Database Management** | MySQL and MariaDB support with phpMyAdmin |
| **SSL Certificates** | Let's Encrypt integration for free SSL certificates |
| **Firewall Configuration** | CSF (ConfigServer Security & Firewall) and Fail2ban integration |
| **Multi-PHP** | Support for multiple PHP versions (5.6 through 8.x) |
| **Two-Factor Authentication** | 2FA for enhanced security |
| **API Access** | REST API for automation and integration |
| **Backup Management** | Scheduled backups with remote storage options |

---

## System Requirements

### Supported Operating Systems

| Distribution | Versions |
|--------------|----------|
| **Ubuntu** | 20.04 LTS, 22.04 LTS, 24.04 LTS (recommended) |
| **CentOS / AlmaLinux / Rocky Linux** | 7, 8, 9 |
| **Debian** | 11, 12 |

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 1 core | 2+ cores |
| **RAM** | 1 GB | 2+ GB |
| **Storage** | 10 GB | 20 GB+ |
| **Architecture** | 64-bit (x86_64) only | 64-bit (x86_64) only |

### Additional Notes

- Installation must be performed on a **fresh OS installation**
- Root or sudo privileges required
- System must have a valid FQDN hostname
- Ports 80 and 443 must be open

---

## Installation Guide

### Prerequisites

- Fresh installation of a supported operating system
- Root access via SSH
- Fully qualified domain name (FQDN) for the server hostname

### Step 1: Connect to Your Server via SSH

```bash
ssh root@your-server-ip
