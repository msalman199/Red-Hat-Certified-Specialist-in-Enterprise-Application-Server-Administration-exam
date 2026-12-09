# 🚀 Lab 2: Configuring JAVA_HOME and JBOSS_HOME Environment Variables

![Java](https://img.shields.io/badge/Java-JDK-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![JBoss EAP](https://img.shields.io/badge/JBoss-EAP-red?style=for-the-badge&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Administration-black?style=for-the-badge&logo=linux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Scripting-green?style=for-the-badge&logo=gnubash&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red_Hat-Enterprise-red?style=for-the-badge&logo=redhat&logoColor=white)

## 📌 Overview

Welcome to **Lab 2: Configuring JAVA_HOME and JBOSS_HOME Environment Variables**.

In this hands-on lab, we explore how to configure essential environment variables required for Java applications and JBoss Enterprise Application Platform (EAP) on Linux systems.

The `JAVA_HOME` variable identifies the Java Development Kit (JDK) installation directory, while `JBOSS_HOME` identifies the JBoss EAP/WildFly installation directory.

We also configure persistent environment variables using the `~/.bashrc` file, verify their values, and create verification scripts to simplify ongoing environment management.

## 🎯 Lab Objectives

- Understand Linux environment variables.
- Configure the `JAVA_HOME` environment variable.
- Configure the `JBOSS_HOME` environment variable.
- Modify the `~/.bashrc` configuration file.
- Make environment variables persistent across terminal sessions.
- Verify environment variable configurations.
- Create environment verification scripts.
- Troubleshoot common environment variable configuration problems.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Linux | Operating System |
| Java JDK | Java Development Environment |
| JBoss EAP | Enterprise Application Server |
| Bash Shell | Environment Configuration |
| ~/.bashrc | Persistent Shell Configuration |
| Shell Scripting | Environment Verification |
| Terminal | Command-Line Administration |

## 📂 Environment Variables Explained

### ☕ 1. JAVA_HOME

`JAVA_HOME` specifies the installation directory of the Java Development Kit.

Example:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
```

Verify the configuration:

```bash
echo $JAVA_HOME
```

Check Java installation:

```bash
java -version
javac -version
```

### 🚀 2. JBOSS_HOME

`JBOSS_HOME` specifies the installation directory of JBoss EAP or WildFly.

Example:

```bash
export JBOSS_HOME=/opt/jboss-eap
```

Verify the configuration:

```bash
echo $JBOSS_HOME
```

Check the installation directory:

```bash
ls -la $JBOSS_HOME
```

## ⚙️ Lab Implementation

### 1️⃣ Configure JAVA_HOME

Identify the Java installation directory and configure the `JAVA_HOME` environment variable.

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
```

### 2️⃣ Configure JBOSS_HOME

Set the JBoss EAP installation directory:

```bash
export JBOSS_HOME=/opt/jboss-eap
```

### 3️⃣ Update the ~/.bashrc File

Open the Bash configuration file:

```bash
nano ~/.bashrc
```

Add the following configuration:

```bash
# Java Environment Configuration
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk

# JBoss EAP Environment Configuration
export JBOSS_HOME=/opt/jboss-eap

# Update PATH
export PATH=$JAVA_HOME/bin:$JBOSS_HOME/bin:$PATH
```

Save the file and reload the configuration:

```bash
source ~/.bashrc
```

**Note:** Replace the example Java and JBoss paths with the actual installation directories on your system.

### 4️⃣ Verify Environment Variables

Check the configured variables:

```bash
echo $JAVA_HOME
echo $JBOSS_HOME
```

Verify Java:

```bash
java -version
```

Verify JBoss EAP:

```bash
ls $JBOSS_HOME/bin
```

### 5️⃣ Create an Environment Verification Script

Create a verification script:

```bash
nano verify_environment.sh
```

Add the following script:

```bash
#!/bin/bash

echo "=================================="
echo " Environment Configuration Check"
echo "=================================="

# Check JAVA_HOME
if [ -n "$JAVA_HOME" ] && [ -d "$JAVA_HOME" ]; then
    echo "[SUCCESS] JAVA_HOME is configured."
    echo "JAVA_HOME: $JAVA_HOME"
else
    echo "[ERROR] JAVA_HOME is missing or invalid."
fi

# Check JBOSS_HOME
if [ -n "$JBOSS_HOME" ] && [ -d "$JBOSS_HOME" ]; then
    echo "[SUCCESS] JBOSS_HOME is configured."
    echo "JBOSS_HOME: $JBOSS_HOME"
else
    echo "[ERROR] JBOSS_HOME is missing or invalid."
fi

# Check Java version
if command -v java >/dev/null 2>&1; then
    echo "[SUCCESS] Java is installed."
    java -version
else
    echo "[ERROR] Java command not found."
fi

echo "=================================="
echo " Environment Check Completed"
echo "=================================="
```

Make the script executable:

```bash
chmod +x verify_environment.sh
```

Run the verification script:

```bash
./verify_environment.sh
```

## 🔍 Troubleshooting

| Problem | Possible Solution |
|---|---|
| JAVA_HOME is not set | Configure JAVA_HOME in ~/.bashrc |
| JBOSS_HOME is missing | Verify the JBoss installation path |
| Java command not found | Check Java installation and PATH |
| Changes are not persistent | Reload ~/.bashrc |
| Incorrect installation directory | Verify the actual directory location |
| Permission denied | Check file permissions and directory access |

Useful troubleshooting commands:

```bash
echo $JAVA_HOME
echo $JBOSS_HOME
echo $PATH

which java
which javac

java -version

ls -ld $JAVA_HOME
ls -ld $JBOSS_HOME
```

## 📚 Key Learning Outcomes

After completing this lab, I gained practical experience in:

- Managing Linux environment variables.
- Configuring Java development environments.
- Setting up JBoss EAP environment variables.
- Managing persistent Bash configurations.
- Automating environment verification with shell scripts.
- Troubleshooting Java and JBoss configuration issues.
- Preparing Linux environments for enterprise Java deployments.

## 🔐 Why Environment Variables Matter

Environment variables play an important role in enterprise application server administration.

**Enterprise Application Deployment:** Java applications and application servers use environment variables to locate essential resources and runtime components.

**DevOps Automation:** Deployment pipelines, automation scripts, and configuration management tools rely on environment variables.

**Security:** Consistent environment configuration helps reduce configuration errors and supports secure application deployment practices.

**Portability:** Environment variables make it easier to configure applications across development, testing, and production environments.

## 🎓 Red Hat Certification Relevance

This lab supports preparation for the:

**Red Hat Certified Specialist in Enterprise Application Server Administration**

Understanding Java and JBoss environment configuration is an important foundation for managing enterprise application servers and preparing application environments.

## 🚀 Next Steps

With `JAVA_HOME` and `JBOSS_HOME` successfully configured, the next learning objectives include:

- Deploying Java applications to JBoss EAP.
- Configuring application-specific environment variables.
- Creating automated application deployment scripts.
- Managing JBoss EAP startup and shutdown operations.
- Configuring application server security.
- Managing enterprise application server resources.

## 🏆 Lab Conclusion

Congratulations! I have successfully completed **Lab 2: Configuring JAVA_HOME and JBOSS_HOME Environment Variables**.

Throughout this hands-on lab, I configured the `JAVA_HOME` environment variable to identify the Java installation directory and established `JBOSS_HOME` for the JBoss EAP/WildFly installation.

I also modified the `~/.bashrc` configuration file to make environment variables persistent across terminal sessions, verified the configuration using Linux commands, and created shell scripts for ongoing environment validation.

Additionally, I explored troubleshooting techniques for common environment variable configuration problems.

This practical experience strengthened my Linux administration, Bash scripting, and enterprise Java environment management skills.

**Another step forward in my Red Hat Enterprise Application Server Administration journey!** 🚀

---

## 👨‍💻 Author

**Hafiz Muhammad Salman**

Cloud DevOps Engineer | Linux Administrator

- 🐙 GitHub: https://github.com/msalman199
- 💼 LinkedIn: https://www.linkedin.com/in/muhammad-salman-519359350/

---

⭐ If you find this repository helpful, don't forget to give it a star!

### 🏷️ Tags

`#JBossEAP` `#Java` `#JAVA_HOME` `#JBOSS_HOME` `#LinuxAdministration` `#BashScripting` `#RedHat` `#DevOps` `#EnterpriseJava` `#SystemAdministration` `#RedHatCertification`
