# 🚀 Lab 1: Installing JBoss EAP in Domain Mode

![JBoss EAP](https://img.shields.io/badge/JBoss-EAP-red?style=for-the-badge&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Administration-black?style=for-the-badge&logo=linux&logoColor=white)
![Java](https://img.shields.io/badge/Java-Enterprise-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red%20Hat-Enterprise-red?style=for-the-badge&logo=redhat&logoColor=white)

## 📌 Overview

Welcome to **Lab 1: Installing JBoss EAP in Domain Mode**.

In this hands-on lab, we explore the installation and initial configuration of JBoss Enterprise Application Platform (EAP) on a Linux system. The primary objective is to establish a working JBoss EAP environment in domain mode and understand its architecture, management capabilities, and enterprise application server administration fundamentals.

Domain mode provides centralized management of multiple JBoss EAP server instances, making it an essential component of enterprise Java application infrastructure.

## 🎯 Lab Objectives

- Understand JBoss EAP and its enterprise application server architecture.
- Download and install JBoss EAP on a Linux system.
- Configure the JBoss EAP installation directory.
- Start JBoss EAP in domain mode.
- Verify the installation and running processes.
- Access the JBoss EAP management interface.
- Understand domain controllers, host controllers, and server groups.
- Gain practical experience with JBoss EAP CLI and management tools.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| JBoss EAP | Enterprise Java Application Server |
| Linux | Operating System |
| Java (JDK) | Java Runtime Environment |
| JBoss CLI | Command-Line Management |
| Domain Mode | Centralized Server Management |
| Management Console | Server Administration |

## 📂 Installation Directory

The JBoss EAP installation was configured in the following standard directory:

```bash
/opt/jboss-eap
```

This directory contains the essential JBoss EAP configuration files, binaries, modules, deployment resources, and management scripts.

## ⚙️ Key Lab Activities

### 1️⃣ Downloading and Installing JBoss EAP

Downloaded the JBoss EAP distribution and installed it on the Linux system.

### 2️⃣ Configuring the Installation Directory

Configured the installation under:

```bash
/opt/jboss-eap
```

### 3️⃣ Starting JBoss EAP in Domain Mode

Successfully launched the JBoss EAP server using its domain configuration.

### 4️⃣ Verifying the Installation

Checked running processes and verified that the application server started successfully.

### 5️⃣ Accessing the Management Interface

Verified access to the JBoss EAP management interface to confirm that the server was operational.

### 6️⃣ Understanding Domain Architecture

Explored the main components of JBoss EAP domain mode:

- **Domain Controller:** Provides centralized management of the domain.
- **Host Controller:** Manages server instances running on an individual host.
- **Server Groups:** Organize server instances that share configurations and deployments.
- **Managed Servers:** Run enterprise Java applications under domain management.

## 🏗️ JBoss EAP Domain Architecture

```text
                JBoss EAP Domain
                       |
               Domain Controller
                       |
          ---------------------------
          |                         |
     Host Controller 1         Host Controller 2
          |                         |
     -------------             -------------
     |           |             |           |
   Server 1   Server 2       Server 3   Server 4
     |           |             |           |
     -------- Server Groups ------------
                       |
              Enterprise Applications
```

## 📚 Key Learning Outcomes

By completing this lab, I gained practical knowledge of:

- JBoss EAP installation and configuration.
- Domain mode architecture and centralized administration.
- Linux-based application server management.
- Starting and monitoring JBoss EAP services.
- Management interfaces and command-line administration.
- Enterprise application server infrastructure.

## 🎓 Certification Relevance

This lab supports preparation for the:

**Red Hat Certified Specialist in Enterprise Application Server Administration**

It establishes foundational knowledge of JBoss EAP installation, domain architecture, server management, and enterprise application server administration.

## 🚀 Next Steps

After successfully completing this installation lab, the next learning objectives include:

- Configuring JBoss EAP server groups.
- Managing domain and host controllers.
- Deploying enterprise Java applications.
- Implementing application server clustering.
- Configuring security and user management.
- Monitoring and optimizing application server performance.
- Managing enterprise application deployments.

## 🏆 Lab Conclusion

Congratulations! I have successfully completed **Lab 1: Installing JBoss EAP in Domain Mode**.

Throughout this hands-on lab, I downloaded and installed JBoss EAP on a Linux system, configured the installation in the `/opt/jboss-eap` directory, and successfully started the application server in domain mode.

I also verified the installation by examining running processes, accessing the management interface, and exploring the fundamental components of JBoss EAP domain architecture, including domain controllers, host controllers, and server groups.

This practical experience strengthened my understanding of enterprise application server administration and provided a solid foundation for managing scalable Java application environments.

Domain mode is particularly important in enterprise production environments because it enables centralized configuration, administration, and management of multiple application server instances.

**One more step forward in my Red Hat Enterprise Application Server Administration journey!** 🚀

---

### 👨‍💻 Author

**Hafiz Muhammad Salman**

Cloud DevOps Engineer | Linux Administrator

- 🐙 GitHub: https://github.com/msalman199
- 💼 LinkedIn: https://www.linkedin.com/in/muhammad-salman-519359350/

---

⭐ If you find this repository helpful, don't forget to give it a star!

**#JBossEAP #RedHat #Linux #Java #EnterpriseJava #ApplicationServer #DomainMode #DevOps #SystemAdministration #RedHatCertification**
