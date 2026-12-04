# Multi-Tier Application Infrastructure Deployment

## Project Overview

Deployed a multi-tier Java web application across five independent Linux virtual machines using Vagrant and Oracle VirtualBox.

The infrastructure consists of four CentOS VMs and one Ubuntu VM for the Nginx web server.

The project was implemented using both manual and automated provisioning approaches to demonstrate hands-on service configuration and infrastructure automation.

## Architecture

```mermaid
flowchart TD
    U[User / Browser] -->|HTTP 80| N[Nginx - Ubuntu]
    N -->|8080| T[Tomcat - CentOS]
    T -->|3306| D[MariaDB - CentOS]
    T -->|11211| M[Memcached - CentOS]
    T -->|5672| R[RabbitMQ - CentOS]
```

## Infrastructure

| Hostname | Operating System | Service | Port |
|----------|------------------|---------|------|
| web01 | Ubuntu | Nginx | 80 |
| app01 | CentOS | Apache Tomcat | 8080 |
| db01 | CentOS | MariaDB | 3306 |
| mc01 | CentOS | Memcached | 11211 |
| rmq01 | CentOS | RabbitMQ | 5672 |

## Technology Stack

- **Virtualization:** Oracle VirtualBox
- **Infrastructure Provisioning:** Vagrant
- **Operating Systems:** Ubuntu, CentOS
- **Automation:** Bash, Vagrant Provisioning
- **Web Server:** Nginx
- **Application Server:** Apache Tomcat
- **Database:** MariaDB
- **Caching:** Memcached
- **Message Broker:** RabbitMQ
- **Application Runtime:** Java 17
- **Build Tool:** Apache Maven
- **Version Control:** Git

## Provisioning Approaches

### Manual Provisioning

- Provisioned five Linux VMs using Vagrant and VirtualBox.
- Accessed individual VMs through SSH.
- Manually installed and configured application services.
- Configured networking, hostname resolution, and firewall rules.
- Built and deployed the Java application using Maven and Tomcat.

### Automated Provisioning

- Automated infrastructure and service provisioning using Vagrant.
- Automated package installation and service configuration using Bash scripts.
- Automated application build and deployment.
- Established a repeatable infrastructure deployment process.
- Reduced manual intervention during deployment.

## Deployment Order

1. MariaDB
2. Memcached
3. RabbitMQ
4. Apache Tomcat
5. Nginx

## Skills Demonstrated

- Linux System Administration
- Infrastructure Provisioning and Virtualization
- Manual and Automated Provisioning
- Bash Scripting
- Infrastructure Automation
- Multi-Tier Application Deployment
- Linux Package Management
- Networking and Firewall Configuration
- Reverse Proxy Configuration
- Application Build and Deployment
- Service Management and Troubleshooting

## Project Outcome

Successfully deployed a functional multi-tier Java web application across five independent Linux virtual machines using both manual and automated provisioning approaches.

Demonstrated practical experience in Linux administration, infrastructure automation, service integration, and repeatable application deployment.

## Acknowledgements

Original application source code:
[VProfile Project](https://github.com/hkhcoder/vprofile-project)

This repository showcases my hands-on infrastructure provisioning, automation, service configuration, and application deployment.