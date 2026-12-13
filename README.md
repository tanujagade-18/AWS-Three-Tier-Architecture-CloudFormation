# AWS Three-Tier Web Application Deployment using CloudFormation

## Project Overview

This project demonstrates the deployment of a Three-Tier Web Application Architecture on AWS using AWS CloudFormation.

The infrastructure was provisioned in the Mumbai AWS Region (`ap-south-1`). The project includes a VPC, public and private subnets, EC2 instances, Internet Gateway, NAT Gateway, Route Tables, Security Groups, and an Amazon RDS MySQL database.

The application deployment uses Nginx as a reverse proxy, Apache Tomcat as the Java application server, and MySQL RDS as the database layer.

## Project Objectives

- Understand and implement AWS Three-Tier Architecture.
- Automate infrastructure provisioning using AWS CloudFormation.
- Configure VPC networking with public and private subnets.
- Deploy a Java web application using Apache Tomcat.
- Configure Nginx reverse proxy.
- Integrate the application with Amazon RDS MySQL.
- Understand AWS networking, security, and deployment troubleshooting.

## Architecture

```mermaid
flowchart TD
    U[Users / Internet]
    IGW[Internet Gateway]
    subgraph VPC[AWS VPC - 10.0.0.0/16]
        subgraph PUB[Public Subnet - 10.0.1.0/24]
            P[EC2 - Proxy Server]
            N[Nginx Reverse Proxy]
        end
        subgraph APP[Private Subnet - 10.0.2.0/24]
            A[EC2 - Application Server]
            T[Apache Tomcat]
            WAR[Student WAR Application]
        end
        subgraph DB[Private Subnet - 10.0.3.0/24]
            D[EC2 - Database Server]
            R[Amazon RDS MySQL]
        end
        NAT[NAT Gateway]
    end
    U --> IGW
    IGW --> P
    P --> N
    N --> T
    T --> WAR
    WAR --> R
    PUB --> NAT
    NAT --> APP
    NAT --> DB
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure as Code |
| Amazon VPC | Isolated network environment |
| Amazon EC2 | Proxy, application, and database server instances |
| Public Subnet | Hosts the proxy server |
| Private Subnets | Hosts internal application and database resources |
| Internet Gateway | Internet connectivity for public subnet |
| NAT Gateway | Outbound internet access for private resources |
| Route Tables | Network traffic routing |
| Security Groups | Instance and database traffic control |
| Amazon RDS MySQL | Managed relational database |

## Technology Stack

- Linux (Amazon Linux 2023)
- Nginx
- Apache Tomcat 9
- Java
- MySQL
- JDBC MySQL Connector
- Git & GitHub
- AWS CloudFormation

## Infrastructure Configuration

| Resource | Configuration |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet 2 | 10.0.2.0/24 |
| Private Subnet 3 | 10.0.3.0/24 |
| EC2 Instances | 3 |
| Proxy Server | Nginx |
| Application Server | Apache Tomcat |
| Database Engine | MySQL RDS |
| Database Name | applicationdb |

## Deployment Process

### 1. Infrastructure Provisioning

- Created the AWS infrastructure using CloudFormation.
- Configured VPC, subnets, Internet Gateway, NAT Gateway, and Route Tables.
- Provisioned EC2 instances and Amazon RDS.
- Configured Security Groups for required communication.

### 2. Proxy Server Configuration

- Connected to the public EC2 instance using SSH.
- Installed and configured Nginx.
- Configured Nginx as a reverse proxy to forward application requests to the private application server.

### 3. Application Server Configuration

- Connected to the private application server through the proxy/bastion server.
- Installed Java and Git.
- Downloaded the application source code from GitHub.
- Downloaded and configured Apache Tomcat.
- Deployed the `student.war` application in the Tomcat `webapps` directory.
- Added the MySQL JDBC Connector to Tomcat's library directory.

### 4. Database Configuration

- Provisioned Amazon RDS MySQL.
- Configured the database `applicationdb`.
- Configured JDBC connectivity between the Java application and MySQL RDS.
- Used the RDS endpoint for database connection configuration.

### 5. Application Validation

- Verified Nginx service status.
- Verified Tomcat version and running process.
- Confirmed WAR file deployment and extraction.
- Accessed the web application through the proxy server's public endpoint.

## Project Screenshots

Screenshots are available in the `screenshots/` directory.

Evidence includes:

- CloudFormation stack creation
- VPC and subnet configuration
- Internet Gateway and NAT Gateway
- Public and private Route Tables
- EC2 instances
- RDS database
- Security Groups
- Nginx service status
- Tomcat application server
- WAR file deployment
- Web application output

## Challenges & Troubleshooting

### CloudFormation RDS Password Validation

During initial stack deployment, the RDS password parameter failed validation due to unsupported special characters.

**Solution:** Updated the password to meet the RDS password validation requirements and redeployed the stack successfully.

### Private EC2 Connectivity

Private EC2 instances were not directly accessible from the internet.

**Solution:** Used the public proxy/bastion server to establish SSH connectivity to the private application server.

### Tomcat Application Deployment

The Java WAR application needed to be deployed under the Tomcat webapps directory.

**Solution:** Copied `student.war` to `/opt/tomcat/webapps/` and verified its extraction into the `student` directory.

## Security Considerations

- Private application and database resources should not be directly exposed to the internet.
- SSH access should be restricted to trusted IP addresses.
- Database access should be limited to authorized application resources.
- Never commit PEM files, credentials, database passwords, or secrets to GitHub.
- Avoid unrestricted inbound rules such as `0.0.0.0/0` for SSH.
- Use AWS Secrets Manager or another secure mechanism for database credentials in production.
- Review and restrict the CloudFormation `AdminCidr` parameter before deployment.

## Cleanup

To avoid unnecessary AWS charges:

1. Open AWS CloudFormation.
2. Select the deployed project stack.
3. Choose **Delete**.
4. Confirm deletion after ensuring that no required data needs to be retained.

Note: NAT Gateway and RDS can incur charges while running.

## Learning Outcomes

Through this project, I gained hands-on experience with:

- AWS CloudFormation and Infrastructure as Code
- AWS VPC and subnet networking
- Public and private EC2 connectivity
- Nginx reverse proxy configuration
- Apache Tomcat Java application deployment
- Amazon RDS MySQL integration
- Linux administration and SSH
- AWS troubleshooting and resource management

## GitHub Repository

[View Project Source Code](https://github.com/tanujagade-18/AWS-Three-Tier-Architecture-CloudFormation)

## Author

**Tanuja Santosh Gade**

Aspiring AWS Cloud Engineer

GitHub: [tanujagade-18](https://github.com/tanujagade-18)
