# 🔐 Lab 3: Managing Users and Roles in JBoss EAP

![JBoss EAP](https://img.shields.io/badge/JBoss-EAP-red?style=for-the-badge&logo=redhat&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red_Hat-Enterprise-red?style=for-the-badge&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Administration-black?style=for-the-badge&logo=linux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Scripting-green?style=for-the-badge&logo=gnubash&logoColor=white)
![Security](https://img.shields.io/badge/Security-Access_Control-blue?style=for-the-badge&logo=letsencrypt&logoColor=white)

## 📌 Overview

Welcome to **Lab 3: Managing Users and Roles in JBoss EAP**.

In this hands-on lab, we explore user management and access control in JBoss Enterprise Application Platform (EAP).

User management is an essential part of enterprise application server administration. JBoss EAP provides the `add-user.sh` utility to create management users and application users, configure authentication, and establish appropriate access permissions.

Throughout this lab, we work with user creation, role assignment, authentication testing, security best practices, and automation scripts.

## 🎯 Lab Objectives

- Understand JBoss EAP user management.
- Learn how to use the `add-user.sh` utility.
- Create management users.
- Create application users.
- Configure user roles and groups.
- Implement role-based access control (RBAC).
- Test authentication through the Management Console.
- Verify user authentication through the JBoss CLI.
- Apply security best practices.
- Automate batch user creation and management.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| JBoss EAP | Enterprise Application Server |
| Linux | Operating System |
| add-user.sh | User Management Utility |
| JBoss CLI | Command-Line Administration |
| Management Console | Web-Based Administration |
| Bash | Automation Scripting |
| RBAC | Role-Based Access Control |

## 🔐 Understanding JBoss EAP User Types

JBoss EAP supports two primary categories of users.

### 1️⃣ Management Users

Management users are responsible for administrative operations.

They can access management interfaces and perform authorized administrative tasks.

Examples:
- Managing server configurations.
- Monitoring application server resources.
- Managing deployments.
- Configuring datasources.
- Managing server groups.

### 2️⃣ Application Users

Application users authenticate to applications deployed on JBoss EAP.

Their permissions depend on the application's configured security mechanisms, roles, and authorization policies.

Examples:
- Accessing enterprise applications.
- Authenticating to secured application resources.
- Accessing role-protected services.

## ⚙️ Lab Implementation

### 1️⃣ Locate the add-user.sh Script

Navigate to the JBoss EAP installation directory:

```bash
cd /opt/jboss-eap/bin
```

Locate the user management script:

```bash
ls -l add-user.sh
```

This utility allows administrators to create and manage JBoss EAP users.

### 2️⃣ Create a Management User

Execute the following command:

```bash
./add-user.sh
```

Select the management user option when prompted.

Provide the following information:

- Username
- Password
- Password confirmation
- Appropriate management groups

The utility updates the relevant JBoss EAP user configuration files.

### 3️⃣ Create an Application User

Run the user management utility again:

```bash
./add-user.sh
```

Select the application user option.

Provide the required username, password, and application roles or groups.

**Note:** Application roles must also be mapped to application permissions through the application's security configuration.

### 4️⃣ Configure User Roles and Groups

JBoss EAP supports role-based access control for management operations.

Common management roles include:

| Role | Description |
|---|---|
| Monitor | Read-only access to monitoring information |
| Operator | Operational management capabilities |
| Maintainer | General management capabilities |
| Deployer | Application deployment permissions |
| Administrator | Broad administrative permissions |
| Auditor | Security and configuration auditing |
| SuperUser | Full administrative privileges |

Assign only the permissions required for each user's responsibilities.

**Security recommendation:** Avoid assigning Administrator or SuperUser privileges to ordinary users.

### 5️⃣ Test User Authentication

After creating users, verify their authentication.

**Management Console:**

1. Start JBoss EAP.
2. Open the Management Console.
3. Enter the management username.
4. Enter the configured password.
5. Verify successful authentication.

**JBoss CLI:**

Navigate to the JBoss EAP binary directory:

```bash
cd /opt/jboss-eap/bin
```

Connect to the management interface:

```bash
./jboss-cli.sh --connect
```

Use the configured management credentials when authentication is requested.

Verify the server status:

```bash
:read-attribute(name=server-state)
```

### 6️⃣ Implement Security Best Practices

Follow these important security recommendations:

- Use strong and unique passwords.
- Apply the principle of least privilege.
- Assign appropriate roles and groups.
- Protect management configuration files.
- Restrict access to administrative interfaces.
- Avoid sharing administrator credentials.
- Review user accounts regularly.
- Maintain appropriate audit records.

### 7️⃣ Create an Automation Script for User Management

Create a Bash script:

```bash
nano user_management.sh
```

Add the following example:

```bash
#!/bin/bash

JBOSS_HOME="/opt/jboss-eap"
ADD_USER="$JBOSS_HOME/bin/add-user.sh"

echo "===================================="
echo " JBoss EAP User Management"
echo "===================================="

if [ ! -x "$ADD_USER" ]; then
    echo "[ERROR] add-user.sh not found or not executable."
    exit 1
fi

echo "[SUCCESS] JBoss EAP user utility found."

echo ""
echo "Select an operation:"
echo "1. Create Management User"
echo "2. Create Application User"
echo "3. Exit"

read -rp "Enter your choice: " choice

case "$choice" in
    1)
        echo "Starting Management User Creation..."
        "$ADD_USER"
        ;;
    2)
        echo "Starting Application User Creation..."
        "$ADD_USER"
        ;;
    3)
        echo "Exiting User Management..."
        exit 0
        ;;
    *)
        echo "[ERROR] Invalid selection."
        exit 1
        ;;
esac

echo ""
echo "User management operation completed."
```

Make the script executable:

```bash
chmod +x user_management.sh
```

Execute the script:

```bash
./user_management.sh
```

**Note:** This interactive script launches the official JBoss user utility. It does not automatically assign management roles or application authorization policies.

## 🔍 Troubleshooting

| Problem | Possible Solution |
|---|---|
| add-user.sh not found | Verify the JBoss EAP installation directory |
| Permission denied | Check script execution permissions |
| Authentication failed | Verify username and password |
| Management Console login failed | Check management user configuration |
| Insufficient permissions | Review assigned management roles |
| CLI connection failed | Verify that JBoss EAP is running |
| User configuration issues | Inspect the relevant configuration files |

Useful commands:

```bash
cd /opt/jboss-eap/bin

ls -l add-user.sh

./add-user.sh

./jboss-cli.sh --connect
```

## 📚 Key Learning Outcomes

After completing this lab, I gained practical experience in:

- Managing JBoss EAP management users.
- Creating application users.
- Working with the `add-user.sh` utility.
- Understanding roles and groups.
- Implementing role-based access control.
- Testing authentication through management interfaces.
- Using JBoss CLI for administration.
- Applying enterprise security best practices.
- Automating user management with Bash scripting.

## 🛡️ Why User Management Matters

User management is a fundamental security component of enterprise application servers.

**Access Control:** Ensures that only authorized personnel can access administrative functions.

**Role-Based Permissions:** Allows administrators to assign permissions according to individual responsibilities.

**Security Enforcement:** Helps maintain consistent security policies throughout the application server environment.

**Compliance and Auditing:** Supports accountability through controlled access and appropriate audit records.

**Enterprise Security:** Reduces unauthorized access and limits unnecessary administrative privileges.

## 🎓 Red Hat Certification Relevance

This lab supports preparation for the:

**Red Hat Certified Specialist in Enterprise Application Server Administration**

Understanding JBoss EAP user management, authentication, role assignment, and security configuration is important for enterprise application server administration.

## 🚀 Next Steps

After successfully completing this lab, the next learning objectives include:

- Deploying Java applications to JBoss EAP.
- Configuring enterprise datasources.
- Managing application deployments.
- Implementing advanced authentication mechanisms.
- Configuring SSL/TLS security.
- Managing application security domains.
- Implementing advanced access control.
- Monitoring and auditing application server security.

## 🏆 Lab Conclusion

Congratulations! I have successfully completed **Lab 3: Managing Users and Roles in JBoss EAP**.

Throughout this hands-on lab, I mastered the `add-user.sh` utility for creating both management and application users in JBoss EAP. I also explored user roles and groups, implemented access control concepts, and tested authentication through the Management Console and CLI interfaces.

Additionally, I learned important enterprise security practices, including proper file permissions, password policies, least-privilege access, and automated user management using Bash scripts.

This practical experience strengthened my understanding of authentication, authorization, and role-based access control in enterprise Java application server environments.

Secure user management is essential for protecting production infrastructure and ensuring that administrative privileges are assigned appropriately.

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

`#JBossEAP` `#RedHat` `#LinuxAdministration` `#UserManagement` `#AccessControl` `#RBAC` `#BashScripting` `#EnterpriseJava` `#CyberSecurity` `#DevOps` `#SystemAdministration` `#RedHatCertification`
