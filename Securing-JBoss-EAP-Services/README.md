# 🔐 JBoss EAP – LDAP Integration and SSL/TLS Security

![JBoss EAP](https://img.shields.io/badge/JBoss%20EAP-Enterprise%20Application%20Server-red?style=for-the-badge&logo=redhat)
![Red Hat](https://img.shields.io/badge/Red%20Hat-Enterprise%20Security-red?style=for-the-badge&logo=redhat)
![LDAP](https://img.shields.io/badge/LDAP-Authentication-blue?style=for-the-badge)
![SSL/TLS](https://img.shields.io/badge/SSL--TLS-Encryption-green?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-Application-orange?style=for-the-badge&logo=openjdk)
![Status](https://img.shields.io/badge/Lab-Completed-success?style=for-the-badge)

## 📌 Overview

This lab focuses on implementing enterprise-grade security in **JBoss Enterprise Application Platform (EAP)** by integrating LDAP authentication and configuring SSL/TLS encryption.

LDAP integration enables JBoss EAP applications to authenticate users against a centralized directory service. SSL/TLS protects sensitive information transmitted between clients, applications, and server management interfaces.

The lab also covers deploying a secure web application, configuring HTTPS access, protecting management interfaces, and validating authentication and encryption settings.

These configurations are essential for building secure, scalable, and production-ready enterprise Java application environments.

---

## 🎯 Objectives

- Understand LDAP authentication and directory services.
- Integrate LDAP with JBoss EAP security domains.
- Configure centralized enterprise authentication.
- Generate and manage SSL/TLS certificates.
- Configure HTTPS listeners in JBoss EAP.
- Secure application endpoints and management interfaces.
- Deploy a secure Java web application.
- Test LDAP authentication and HTTPS connectivity.
- Troubleshoot common security configuration problems.

---

## 🧰 Technologies & Tools

| Technology | Purpose |
|---|---|
| JBoss EAP | Enterprise application server |
| Red Hat | Enterprise application platform |
| LDAP | Centralized authentication |
| Java | Application development |
| SSL/TLS | Communication encryption |
| HTTPS | Secure web communication |
| Elytron | JBoss EAP security framework |
| Keytool | Certificate and keystore management |
| JBoss CLI | Server configuration and administration |
| Web Application | Security implementation testing |

---

## 🏗️ Security Architecture

The lab demonstrates how LDAP authentication and SSL/TLS encryption work together to protect enterprise applications.

### 🔹 LDAP Authentication Flow

1. A user accesses the application.
2. The application requests authentication.
3. JBoss EAP forwards the authentication request to the configured LDAP directory.
4. LDAP validates the supplied credentials.
5. JBoss EAP applies the configured authorization rules.
6. The application grants or denies access based on the authenticated identity and assigned roles.

### 🔹 SSL/TLS Communication Flow

1. A client connects to the JBoss EAP HTTPS endpoint.
2. The server presents its TLS certificate.
3. The client validates the certificate and establishes an encrypted connection.
4. Application data is transmitted through the secure channel.

### 🔹 Main Security Components

| Component | Description |
|---|---|
| LDAP Server | Stores centralized user and group information |
| Security Domain | Defines authentication and authorization configuration |
| Elytron | Provides JBoss EAP security services |
| Keystore | Stores private keys and certificates |
| Truststore | Stores certificates trusted by the application |
| HTTPS Listener | Accepts encrypted web connections |
| Management Interface | Provides administrative access to JBoss EAP |
| Security Realm | Supports authentication and identity management |

---

## ⚙️ Lab Tasks & Implementation

### 🔹 Task 1: Configure LDAP Integration

LDAP provides centralized user authentication for enterprise environments.

JBoss EAP can integrate with LDAP through its security framework.

First, connect to the JBoss CLI:

```bash
$JBOSS_HOME/bin/jboss-cli.sh --connect
```

Inspect the available security configuration:

```bash
/subsystem=elytron:read-resource(recursive=true)
```

For Elytron-based LDAP authentication, a typical configuration involves:

- LDAP directory connection.
- LDAP directory context.
- LDAP security realm.
- Authentication configuration.
- Security domain.
- Application security integration.

Example LDAP directory connection:

```bash
/subsystem=elytron/dir-context=ldap-context:add(
    url="ldap://ldap.example.com:389",
    principal="cn=jboss,ou=service-accounts,dc=example,dc=com",
    credential-reference={clear-text="CHANGE_ME"}
)
```

> **Security note:** Replace example values with your actual LDAP server details. For production environments, protect directory credentials using Elytron credential stores and use encrypted LDAP connections such as LDAPS or StartTLS.

### 🔹 Task 2: Configure LDAP Security Realm

An Elytron LDAP security realm connects the application server's authentication process to directory users.

Example configuration:

```bash
/subsystem=elytron/ldap-realm=ldap-realm:add(
    dir-context=ldap-context,
    direct-verification=true,
    identity-mapping={
        search-base-dn="ou=users,dc=example,dc=com",
        rdn-identifier="uid",
        attribute-mapping=[]
    }
)
```

The exact identity mapping depends on the LDAP directory structure and authentication requirements.

Inspect the configured realm:

```bash
/subsystem=elytron/ldap-realm=ldap-realm:read-resource
```

### 🔹 Task 3: Configure an Elytron Security Domain

A security domain connects the LDAP security realm with application authentication and authorization.

Example:

```bash
/subsystem=elytron/security-domain=ldap-security-domain:add(
    realms=[{realm=ldap-realm,role-decoder=groups-to-roles}],
    default-realm=ldap-realm,
    permission-mapper=default-permission-mapper
)
```

The role decoder must be configured to match the group information returned by your LDAP directory.

**Benefits:**

- Centralized authentication.
- Consistent identity management.
- Role-based access control.
- Easier enterprise user administration.

### 🔹 Task 4: Generate SSL/TLS Certificates

SSL/TLS certificates help establish encrypted communication between clients and JBoss EAP.

Java Keytool can generate a development certificate and keystore.

Create a keystore:

```bash
keytool -genkeypair \
  -alias jboss-server \
  -keyalg RSA \
  -keysize 3072 \
  -validity 365 \
  -keystore jboss-server.keystore \
  -storetype PKCS12 \
  -dname "CN=jboss.example.com, OU=IT, O=Example, C=PK"
```

Verify the keystore:

```bash
keytool -list -v -keystore jboss-server.keystore
```

Export the certificate:

```bash
keytool -exportcert \
  -alias jboss-server \
  -keystore jboss-server.keystore \
  -file jboss-server.crt
```

**Important:** This example creates a self-signed certificate suitable for lab testing. Production environments should use certificates issued by a trusted Certificate Authority (CA), with appropriate Subject Alternative Names (SANs).

### 🔹 Task 5: Configure SSL/TLS in JBoss EAP

JBoss EAP uses Elytron key stores, key managers, and server SSL contexts to configure secure communication.

A typical configuration includes:

1. Creating or importing a keystore.
2. Configuring an Elytron key store.
3. Creating a key manager.
4. Creating a server SSL context.
5. Assigning the SSL context to the HTTPS listener.

Example Elytron key store:

```bash
/subsystem=elytron/key-store=applicationKS:add(
    path="jboss-server.keystore",
    relative-to="jboss.server.config.dir",
    type="PKCS12",
    credential-reference={clear-text="CHANGE_ME"}
)
```

Create a key manager:

```bash
/subsystem=elytron/key-manager=applicationKM:add(
    key-store=applicationKS,
    credential-reference={clear-text="CHANGE_ME"}
)
```

Create a server SSL context:

```bash
/subsystem=elytron/server-ssl-context=applicationSSC:add(
    key-manager=applicationKM,
    protocols=["TLSv1.3","TLSv1.2"]
)
```

> **Note:** Use the TLS protocols supported by your JBoss EAP release and Java runtime. Older releases may have different management model requirements.

### 🔹 Task 6: Configure the HTTPS Listener

The HTTPS listener provides secure access to deployed web applications.

Inspect the Undertow subsystem:

```bash
/subsystem=undertow:read-resource(recursive=true)
```

A typical HTTPS listener references the configured Elytron SSL context:

```bash
/subsystem=undertow/server=default-server/https-listener=https:add(
    socket-binding=https,
    ssl-context=applicationSSC
)
```

Verify the listener:

```bash
/subsystem=undertow/server=default-server/https-listener=https:read-resource
```

The HTTPS socket binding and listener must be correctly configured for the server's network environment.

### 🔹 Task 7: Secure the Management Interface

The JBoss EAP management interface provides administrative access to server configuration and operations.

It should be protected through:

- Strong administrative authentication.
- Restricted network access.
- HTTPS management access where configured.
- Appropriate management roles.
- Secure credential storage.
- Firewall rules and trusted administrative networks.

Inspect the management interface configuration:

```bash
/core-service=management:read-resource(recursive=true)
```

Check the management HTTP interface:

```bash
/core-service=management/management-interface=http-interface:read-resource
```

**Best Practice:** Do not expose the management interface directly to public networks. Restrict access to authorized administration hosts and networks.

### 🔹 Task 8: Deploy a Secure Web Application

Deploy a Java web application to JBoss EAP to validate LDAP authentication and HTTPS communication.

Example deployment command:

```bash
$JBOSS_HOME/bin/jboss-cli.sh --connect \
  --command="deploy secure-app.war"
```

Check deployment status:

```bash
/deployment=secure-app.war:read-resource
```

Test the application using HTTPS:

```bash
curl -v https://jboss.example.com:8443/secure-app/
```

For a self-signed lab certificate, certificate verification may fail unless the certificate is trusted by the client. Import the appropriate certificate into the client's truststore rather than disabling certificate validation in production.

### 🔹 Task 9: Test LDAP Authentication

Validate the application using an LDAP test account.

Testing should include:

1. Accessing the deployed application.
2. Providing valid LDAP credentials.
3. Confirming successful authentication.
4. Testing access to authorized application resources.
5. Testing invalid credentials.
6. Confirming unauthorized users cannot access protected resources.
7. Checking server logs for authentication failures.

Example LDAP connectivity test:

```bash
ldapsearch -x \
  -H ldap://ldap.example.com:389 \
  -D "cn=jboss,ou=service-accounts,dc=example,dc=com" \
  -W \
  -b "ou=users,dc=example,dc=com" \
  "(uid=testuser)"
```

For encrypted LDAP connections, use an appropriate LDAPS endpoint or configure StartTLS and trusted certificates.

### 🔹 Task 10: Verify HTTPS and TLS Configuration

Check whether the HTTPS endpoint is responding:

```bash
curl -I https://jboss.example.com:8443
```

Inspect the server certificate and TLS handshake:

```bash
openssl s_client \
  -connect jboss.example.com:8443 \
  -servername jboss.example.com
```

Verify the certificate:

```bash
openssl x509 \
  -in jboss-server.crt \
  -text \
  -noout
```

These commands help validate the HTTPS endpoint, certificate details, and TLS handshake.

---

## 🔍 Security Verification Checklist

After completing the lab, verify the following:

- [x] LDAP integration configured.
- [x] LDAP security realm created.
- [x] Security domain configured.
- [x] SSL/TLS certificate generated.
- [x] Keystore and key manager configured.
- [x] HTTPS listener configured.
- [x] Management interface security reviewed.
- [x] Secure web application deployed.
- [x] HTTPS connectivity tested.
- [x] LDAP authentication tested.
- [x] Security-related troubleshooting practiced.

---

## 🛠️ Troubleshooting Guide

| Problem | Possible Cause | Recommended Solution |
|---|---|---|
| LDAP connection failure | Incorrect LDAP URL or network issue | Verify LDAP connectivity and port access |
| LDAP authentication failure | Invalid credentials or identity mapping | Check usernames, passwords, and LDAP attributes |
| User authenticated but access denied | Missing application roles | Review role mapping and authorization configuration |
| SSL handshake failure | Certificate or protocol mismatch | Check certificate chain and TLS settings |
| Certificate not trusted | Missing CA certificate in truststore | Import the trusted CA certificate |
| HTTPS listener unavailable | Incorrect listener or socket binding | Inspect Undertow and socket-binding configuration |
| Management access denied | Incorrect management roles or credentials | Review management authentication and authorization |
| Application deployment failure | Invalid application security configuration | Inspect deployment and server logs |

### Useful Diagnostic Commands

Connect to JBoss CLI:

```bash
$JBOSS_HOME/bin/jboss-cli.sh --connect
```

Inspect Elytron:

```bash
/subsystem=elytron:read-resource(recursive=true)
```

Inspect Undertow:

```bash
/subsystem=undertow:read-resource(recursive=true)
```

Monitor server logs:

```bash
tail -f $JBOSS_HOME/standalone/log/server.log
```

Check the HTTPS port:

```bash
ss -tulnp | grep 8443
```

---

## 🔐 Enterprise Security Best Practices

For production JBoss EAP environments, follow these recommendations:

- Use LDAPS or StartTLS for encrypted LDAP communication.
- Store sensitive credentials in Elytron credential stores.
- Use CA-issued TLS certificates.
- Enable modern TLS protocols and disable obsolete versions.
- Configure certificate renewal and expiration monitoring.
- Apply least-privilege access policies.
- Use role-based authorization for applications and administrators.
- Restrict management interfaces to trusted networks.
- Monitor authentication failures and security events.
- Regularly review LDAP groups and application permissions.
- Back up security configuration and certificate material securely.

---

## 🌍 Real-World Enterprise Applications

### 🏢 Centralized User Management
LDAP allows organizations to manage employee accounts through a central directory instead of maintaining separate application credentials.

### 🔒 Secure Application Communication
HTTPS protects login credentials, business information, and application data while in transit.

### 👥 Role-Based Access Control
Security domains and LDAP group mappings help enforce access permissions for different enterprise users.

### ☁️ Secure Cloud Deployments
TLS and centralized authentication are important for securing JBoss EAP applications deployed in cloud and hybrid environments.

### 🛡️ Compliance and Data Protection
Strong authentication, encrypted communication, and access controls help organizations meet security and compliance requirements.

---

## 🧠 Skills Gained

Through this hands-on lab, I developed practical knowledge of:

- JBoss EAP security administration.
- LDAP integration and centralized authentication.
- Elytron security framework.
- Security domain configuration.
- LDAP identity and role mapping.
- SSL/TLS certificate generation.
- Java Keytool and keystore management.
- HTTPS listener configuration.
- Management interface protection.
- Secure Java web application deployment.
- Authentication and authorization testing.
- Security troubleshooting and validation.

---

## 🏆 Certification Relevance

These hands-on security administration skills support preparation for the:

**Red Hat Certified Specialist in Enterprise Application Server Administration**

Understanding LDAP integration, Elytron security, SSL/TLS encryption, HTTPS configuration, and management interface protection is valuable when administering secure JBoss EAP environments.

---

## 🚀 Next Steps

To expand your enterprise application security knowledge, explore:

1. **Elytron Advanced Security:** Configure advanced authentication and authorization mechanisms.
2. **LDAP Group-to-Role Mapping:** Implement advanced directory group mapping.
3. **Two-Factor Authentication:** Explore additional authentication layers.
4. **Certificate Management:** Practice certificate renewal and CA integration.
5. **Mutual TLS (mTLS):** Configure client certificate authentication.
6. **Secure Management:** Strengthen administrative access controls.
7. **Security Auditing:** Monitor authentication events and access attempts.
8. **High Availability:** Explore secure authentication across clustered JBoss EAP instances.

---

## 📚 Conclusion

In this lab, I successfully implemented enterprise security configurations in JBoss EAP by integrating LDAP authentication, configuring SSL/TLS encryption, securing application endpoints, and protecting management interfaces.

I also deployed and tested a secure web application to validate HTTPS communication, LDAP authentication, and access control.

LDAP integration provides centralized user management, while SSL/TLS protects sensitive information during transmission. Together, these technologies establish a strong security foundation for enterprise Java applications.

These skills are essential for managing production-ready JBoss EAP environments and preparing for the Red Hat Certified Specialist in Enterprise Application Server Administration certification.

---

## 👨‍💻 Author

**Hafiz Muhammad Salman**

Cloud DevOps Engineer | Linux Administrator | AWS & Azure Cloud

- 🌐 **GitHub:** [msalman199](https://github.com/msalman199)
- 💼 **LinkedIn:** [Muhammad Salman](https://www.linkedin.com/in/muhammad-salman-519359350/)

---

## 🏷️ Tags

`JBoss EAP` `Red Hat` `LDAP` `Elytron` `SSL` `TLS` `HTTPS` `Java` `Enterprise Security` `Security Domains` `Authentication` `Authorization` `Keytool` `Keystore` `Truststore` `Undertow` `Application Server Administration` `DevOps` `Linux Administration`

---

⭐ **If you find this repository useful, don't forget to give it a star!**

**Keep Learning | Keep Securing | Keep Building!** 🚀
