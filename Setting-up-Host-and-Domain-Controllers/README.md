# 🚀 Lab 5: Configuring JBoss EAP Domain Controller and Host Controllers

![JBoss EAP](https://img.shields.io/badge/JBoss-EAP-red?style=for-the-badge&logo=redhat&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red_Hat-Enterprise-red?style=for-the-badge&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Administration-black?style=for-the-badge&logo=linux&logoColor=white)
![Java](https://img.shields.io/badge/Java-Enterprise-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Domain Mode](https://img.shields.io/badge/Domain-Centralized_Management-blue?style=for-the-badge)

## 📌 Overview

Welcome to **Lab 5: Configuring JBoss EAP Domain Controller and Host Controllers**.

In this hands-on lab, we explore enterprise-level domain management in JBoss Enterprise Application Platform (EAP).

JBoss EAP domain mode provides centralized administration of multiple application server instances distributed across different machines. It allows administrators to manage configurations, server groups, deployments, and application server resources from a central management point.

Throughout this lab, we configure a domain controller, establish host controller connections, implement secure communication, and verify centralized management functionality.

## 🎯 Lab Objectives

- Understand JBoss EAP domain mode architecture.
- Configure the domain controller.
- Modify `domain.xml` configuration.
- Define server groups and management interfaces.
- Configure host controllers.
- Establish communication between domain and host controllers.
- Configure management users and security realms.
- Verify server registration and operational status.
- Deploy applications across server groups.
- Understand centralized enterprise application server management.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| JBoss EAP | Enterprise Application Server |
| Linux | Operating System |
| Domain Controller | Centralized Domain Management |
| Host Controller | Host-Level Server Management |
| domain.xml | Domain Configuration |
| host.xml | Host Controller Configuration |
| JBoss CLI | Command-Line Administration |
| Management Users | Administrative Authentication |
| Server Groups | Centralized Deployment Management |

## 🏗️ Understanding JBoss EAP Domain Architecture

JBoss EAP domain mode provides centralized configuration and management of multiple application server instances.

### Main Components

**1. Domain Controller**

The domain controller manages the overall domain configuration and coordinates server group configurations and deployments.

**2. Host Controller**

Each physical or virtual host runs a host controller responsible for managing local server instances.

**3. Server Groups**

Server groups organize server instances that share common profiles, socket bindings, and deployment configurations.

**4. Managed Servers**

Managed servers execute enterprise Java applications under domain-wide management.

## 📊 Domain Architecture Diagram

```text
                  JBoss EAP DOMAIN
                         |
                  DOMAIN CONTROLLER
                         |
                  domain.xml
                         |
             -----------------------
             |                     |
       HOST CONTROLLER 1      HOST CONTROLLER 2
             |                     |
          host.xml              host.xml
             |                     |
       -------------           -------------
       |           |           |           |
    Server 1    Server 2    Server 3    Server 4
       |           |           |           |
       -------- SERVER GROUPS -------------
                         |
               ENTERPRISE APPLICATIONS
```

## ⚙️ Lab Implementation

### 1️⃣ Navigate to JBoss EAP Installation

Navigate to the JBoss EAP installation directory:

```bash
cd /opt/jboss-eap
```

Verify the installation:

```bash
ls -la
```

### 2️⃣ Configure the Domain Controller

Navigate to the domain configuration directory:

```bash
cd /opt/jboss-eap/domain/configuration
```

Open the domain configuration file:

```bash
nano domain.xml
```

The `domain.xml` file contains centralized domain configuration, including:

- Server groups.
- Profile configurations.
- Socket binding groups.
- Deployment settings.
- Management-related configuration.

### 3️⃣ Configure Server Groups

Server groups allow administrators to manage multiple application server instances using shared configurations.

Example server group structure:

```xml
<server-groups>
    <server-group name="main-server-group"
                  profile="full">

        <socket-binding-group
            ref="full-sockets"/>

    </server-group>

    <server-group name="application-server-group"
                  profile="full-ha">

        <socket-binding-group
            ref="full-ha-sockets"/>

    </server-group>
</server-groups>
```

**Note:** Ensure that the referenced profiles and socket binding groups exist in the domain configuration.

### 4️⃣ Configure the Host Controller

Open the host configuration file:

```bash
nano /opt/jboss-eap/domain/configuration/host.xml
```

The host configuration defines the host controller identity, domain controller connection, management authentication, and managed server instances.

Example host configuration concept:

```xml
<host name="host-one"
      xmlns="urn:jboss:domain:host:18.0">

    <domain-controller>
        <remote
            protocol="remote"
            host="192.168.1.10"
            port="9990"
            username="host-controller"/>
    </domain-controller>

</host>
```

**Note:** This is an illustrative configuration. The exact XML namespace and connection attributes depend on the installed JBoss EAP version. Configure authentication using the supported Elytron or management security mechanism.

### 5️⃣ Establish Secure Communication

Create a management user on the domain controller:

```bash
cd /opt/jboss-eap/bin

./add-user.sh
```

Configure the appropriate management authentication mechanism for the connecting host controller.

Security considerations:

- Use dedicated management credentials.
- Protect sensitive configuration files.
- Restrict management network access.
- Use secure communication channels.
- Apply appropriate file permissions.

### 6️⃣ Start the Domain Controller

Start the JBoss EAP domain controller:

```bash
cd /opt/jboss-eap/bin

./domain.sh
```

Check the running processes:

```bash
ps aux | grep jboss
```

Review the domain controller logs:

```bash
tail -f /opt/jboss-eap/domain/log/host-controller.log
```

### 7️⃣ Start the Host Controller

On the additional host, configure its `host.xml` connection to the domain controller.

Start the host controller:

```bash
cd /opt/jboss-eap/bin

./domain.sh
```

Verify that the host controller successfully connects and registers with the domain controller.

### 8️⃣ Verify Domain Functionality Using JBoss CLI

Connect to the management interface:

```bash
cd /opt/jboss-eap/bin

./jboss-cli.sh --connect
```

Check domain server status:

```bash
/host=master:read-children-names(child-type=server)
```

List server groups:

```bash
/server-group=*:read-resource
```

Check host controller information:

```bash
/host=*:read-resource
```

Inspect server states:

```bash
/host=master/server=server-one:read-attribute(name=server-state)
```

Replace the example host and server names with your actual domain configuration.

### 9️⃣ Deploy Applications Across Server Groups

JBoss EAP domain mode supports centralized application deployment.

Example deployment command:

```bash
deploy /path/to/application.war \
--server-groups=main-server-group
```

Verify deployment information:

```bash
deployment-info
```

This allows administrators to manage application deployments across multiple managed servers within a server group.

## 🔍 Important Configuration Files

| Configuration File | Purpose |
|---|---|
| `domain.xml` | Centralized domain configuration |
| `host.xml` | Host controller configuration |
| `host-master.xml` | Example master host configuration |
| `host-slave.xml` | Example additional host configuration |
| `logging.properties` | Logging configuration |
| `mgmt-users.properties` | Management user information in applicable legacy configurations |
| `mgmt-groups.properties` | Management group information in applicable legacy configurations |

## 🔐 Security Best Practices

For secure enterprise domain management:

- Use dedicated management accounts.
- Apply least-privilege access policies.
- Protect management interfaces using network restrictions.
- Secure communication between domain and host controllers.
- Use TLS where supported and appropriately configured.
- Protect management credentials.
- Restrict access to `domain.xml` and `host.xml`.
- Regularly review user permissions.
- Monitor host controller and domain controller logs.
- Maintain backups of important configuration files.

## 🔍 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Host controller cannot connect | Verify network connectivity and controller address |
| Authentication failure | Check management credentials and authentication configuration |
| Domain controller unavailable | Verify the domain controller process |
| Server group configuration error | Check profiles and socket binding references |
| Managed server fails to start | Inspect server logs and configuration |
| Deployment failure | Verify deployment permissions and server group configuration |
| Port conflict | Check socket binding configuration |
| Configuration synchronization issue | Review domain and host controller logs |

Useful troubleshooting commands:

```bash
ps aux | grep jboss

ss -tulnp

tail -f /opt/jboss-eap/domain/log/host-controller.log

tail -f /opt/jboss-eap/domain/log/process-controller.log

cd /opt/jboss-eap/bin

./jboss-cli.sh --connect
```

## 📚 Key Learning Outcomes

After completing this lab, I gained practical experience in:

- Configuring JBoss EAP domain controllers.
- Managing host controllers across multiple machines.
- Understanding centralized domain architecture.
- Configuring server groups and management interfaces.
- Establishing secure controller communication.
- Managing enterprise application deployments.
- Monitoring managed server instances.
- Using JBoss CLI for domain administration.
- Troubleshooting distributed application server environments.

## 🚀 Key Benefits of Domain Mode

### 1. Centralized Management
Manage multiple application server instances from a single administrative control point.

### 2. Scalability
Add additional hosts and managed servers as enterprise application requirements grow.

### 3. Configuration Consistency
Maintain consistent configurations across server groups.

### 4. Operational Efficiency
Simplify application deployment, monitoring, and administration.

### 5. Enterprise Readiness
Establish a foundation for scalable and highly available application server environments.

## 🎓 Red Hat Certification Relevance

This lab supports preparation for the:

**Red Hat Certified Specialist in Enterprise Application Server Administration**

Understanding domain controllers, host controllers, server groups, centralized management, and application deployment is important for enterprise JBoss EAP administration.

These skills are particularly valuable when working with distributed enterprise Java application environments.

## 🚀 Next Steps

After successfully completing this lab, the next learning objectives include:

- Configuring advanced server groups.
- Deploying applications across multiple hosts.
- Implementing JBoss EAP clustering.
- Configuring load balancing.
- Implementing high availability.
- Managing advanced security configurations.
- Monitoring application server performance.
- Automating domain administration using Ansible.

## 🏆 Lab Conclusion

Congratulations! I have successfully completed **Lab 5: Configuring JBoss EAP Domain Controller and Host Controllers**.

Throughout this hands-on lab, I configured a JBoss EAP domain controller by working with `domain.xml` to define server groups and management interfaces. I also explored host controller configuration and established communication between domain and host controllers using management authentication and security mechanisms.

Additionally, I verified domain functionality by checking server status, inspecting controller connectivity, and understanding application deployment across server groups.

This practical experience strengthened my knowledge of centralized enterprise application server administration, distributed server management, and scalable Java application infrastructure.

### Key Benefits Achieved

- **Centralized Management:** Established a single point of control for multiple server instances.
- **Scalability:** Learned how additional hosts and servers can be integrated into a domain.
- **Consistency:** Explored uniform configuration and deployment across server groups.
- **Efficiency:** Improved understanding of centralized administration and monitoring.

The domain mode configuration provides an important foundation for building scalable, highly available enterprise application deployments.

**Another milestone achieved in my Red Hat Enterprise Application Server Administration journey!** 🚀

---

## 👨‍💻 Author

**Hafiz Muhammad Salman**

Cloud DevOps Engineer | Linux Administrator

- 🐙 GitHub: https://github.com/msalman199
- 💼 LinkedIn: https://www.linkedin.com/in/muhammad-salman-519359350/

---

⭐ If you find this repository helpful, don't forget to give it a star!

### 🏷️ Tags

`#JBossEAP` `#RedHat` `#DomainController` `#HostController` `#DomainMode` `#LinuxAdministration` `#EnterpriseJava` `#DevOps` `#ApplicationServer` `#HighAvailability` `#ServerManagement` `#RedHatCertification`
