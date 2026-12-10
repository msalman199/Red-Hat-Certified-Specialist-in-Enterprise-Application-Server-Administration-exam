# 🗄️ JBoss EAP – PostgreSQL Non-XA Data Source Configuration

![JBoss EAP](https://img.shields.io/badge/JBoss%20EAP-Enterprise%20Application%20Server-red?style=for-the-badge&logo=redhat)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)
![Java](https://img.shields.io/badge/Java-Enterprise%20Applications-orange?style=for-the-badge&logo=openjdk)
![JDBC](https://img.shields.io/badge/JDBC-Database%20Connectivity-green?style=for-the-badge)
![Domain Mode](https://img.shields.io/badge/JBoss-Domain%20Mode-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed-success?style=for-the-badge)

## 📌 Overview

This lab focuses on configuring and managing a **PostgreSQL non-XA data source in JBoss Enterprise Application Platform (EAP) domain mode**.

A data source provides database connectivity to Java applications through JDBC. JBoss EAP manages database connections using connection pools, allowing applications to reuse connections instead of repeatedly establishing new database sessions.

The lab covers PostgreSQL JDBC driver installation, data source creation, connection pooling, connection validation, timeout settings, performance optimization, and application deployment.

By completing this lab, you gain practical experience managing enterprise database connectivity through the JBoss EAP management CLI.

---

## 🎯 Objectives

- Understand JDBC data sources and non-XA transactions.
- Configure PostgreSQL database connectivity in JBoss EAP.
- Install and register the PostgreSQL JDBC driver.
- Create a non-XA data source in domain mode.
- Configure connection pooling and pool sizing.
- Implement connection validation.
- Configure connection and query timeout settings.
- Deploy an application that uses the configured data source.
- Test database connectivity and application functionality.
- Troubleshoot common database connection issues.

---

## 🧰 Technologies & Tools

| Technology | Purpose |
|---|---|
| JBoss EAP | Enterprise application server |
| PostgreSQL | Relational database |
| JDBC | Java database connectivity |
| PostgreSQL JDBC Driver | Connects Java applications to PostgreSQL |
| JBoss CLI | Server configuration and administration |
| Domain Mode | Centralized management of server instances |
| Java | Enterprise application development |
| Connection Pooling | Database connection management |
| SQL | Database operations and queries |

---

## 🏗️ Architecture Overview

The lab demonstrates how a Java application connects to PostgreSQL through a JBoss EAP managed data source.

### Database Connectivity Flow

1. A Java application requests a database connection.
2. JBoss EAP receives the connection request through the configured JNDI data source.
3. The connection pool provides an available database connection.
4. The JDBC driver communicates with PostgreSQL.
5. PostgreSQL executes the requested SQL operation.
6. The application receives the database result.
7. The connection is returned to the pool for reuse.

### Main Components

| Component | Description |
|---|---|
| PostgreSQL Server | Hosts the application database |
| JDBC Driver | Provides connectivity between Java and PostgreSQL |
| Non-XA Data Source | Manages ordinary JDBC database connections |
| Connection Pool | Reuses database connections |
| JNDI | Provides application access to the data source |
| Domain Controller | Manages centralized JBoss configuration |
| Host Controller | Manages server instances on a host |
| Server Group | Applies shared configuration to managed servers |

---

## ⚙️ Lab Tasks & Implementation

### 🔹 Task 1: Prepare the PostgreSQL Database

First, ensure PostgreSQL is installed and running.

Check PostgreSQL service status:

```bash
sudo systemctl status postgresql
```

Connect to PostgreSQL:

```bash
sudo -u postgres psql
```

Create a database:

```sql
CREATE DATABASE enterprise_db;
```

Create a dedicated application user:

```sql
CREATE USER app_user WITH PASSWORD 'CHANGE_ME';
```

Grant database privileges:

```sql
GRANT CONNECT ON DATABASE enterprise_db TO app_user;
```

Connect to the application database:

```sql
\c enterprise_db
```

Create a sample table:

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(10,2)
);
```

Insert sample data:

```sql
INSERT INTO employees (name, department, salary)
VALUES
('John', 'IT', 5000.00),
('Sarah', 'HR', 4500.00),
('David', 'Finance', 5500.00);
```

Grant table permissions:

```sql
GRANT USAGE ON SCHEMA public TO app_user;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user;

GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO app_user;
```

Verify the records:

```sql
SELECT * FROM employees;
```

> **Security note:** Use a strong password or secret-management mechanism in real environments. Do not commit database credentials to GitHub.

---

### 🔹 Task 2: Configure the PostgreSQL JDBC Driver

JBoss EAP requires a PostgreSQL JDBC driver to communicate with the database.

Download the appropriate PostgreSQL JDBC driver from the official project:

https://jdbc.postgresql.org/

Install or deploy the driver as a JBoss EAP module, depending on your EAP version and lab configuration.

A typical module directory is:

```bash
$JBOSS_HOME/modules/org/postgresql/main/
```

Example module structure:

```text
modules/
└── org/
    └── postgresql/
        └── main/
            ├── postgresql-42.x.x.jar
            └── module.xml
```

Example `module.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<module xmlns="urn:jboss:module:1.9" name="org.postgresql">

    <resources>
        <resource-root path="postgresql-42.x.x.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>

</module>
```

> **Note:** Replace the example driver filename with the actual JAR filename. Module descriptors and dependency requirements vary by JBoss EAP version. Newer installations may use Jakarta-related APIs or driver deployment instead of a manually created module.

---

### 🔹 Task 3: Connect to JBoss EAP CLI

In domain mode, configuration is centrally managed by the domain controller.

Connect to the management CLI:

```bash
$JBOSS_HOME/bin/jboss-cli.sh --connect
```

Inspect the available profiles:

```bash
/profile=full:read-resource
```

List configured server groups:

```bash
:read-children-names(child-type=server-group)
```

Inspect the target profile:

```bash
/profile=full/subsystem=datasources:read-resource(recursive=true)
```

> **Important:** Replace `full` with the profile actually assigned to your target server group. The example assumes a domain profile that includes the data sources subsystem.

---

### 🔹 Task 4: Register the PostgreSQL JDBC Driver

Register the PostgreSQL driver in the data sources subsystem.

Example CLI command:

```bash
/profile=full/subsystem=datasources/jdbc-driver=postgresql:add(
    driver-name=postgresql,
    driver-module-name=org.postgresql,
    driver-class-name=org.postgresql.Driver
)
```

Verify driver registration:

```bash
/profile=full/subsystem=datasources:read-children-resources(
    child-type=jdbc-driver
)
```

The driver must be available to the relevant server instances before the data source can establish database connections.

---

### 🔹 Task 5: Create a Non-XA Data Source

A non-XA data source is appropriate for applications that use a single database resource without requiring distributed XA transactions.

Create the PostgreSQL data source:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:add(
    jndi-name=java:/jdbc/PostgreSQLDS,
    driver-name=postgresql,
    connection-url=jdbc:postgresql://192.168.1.100:5432/enterprise_db,
    user-name=app_user,
    password=CHANGE_ME,
    enabled=true
)
```

Replace the example database IP address, database name, username, and password with your actual environment values.

Verify the data source:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:read-resource
```

### Important Configuration Parameters

| Parameter | Description |
|---|---|
| `jndi-name` | Application lookup name |
| `driver-name` | Registered JDBC driver |
| `connection-url` | PostgreSQL connection address |
| `user-name` | Database username |
| `password` | Database password |
| `enabled` | Enables or disables the data source |

---

### 🔹 Task 6: Configure Connection Pooling

Connection pooling improves application performance by allowing database connections to be reused.

Configure the pool:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=min-pool-size,
    value=5
)
```

Set the maximum pool size:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=max-pool-size,
    value=30
)
```

Configure the initial pool size:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=initial-pool-size,
    value=5
)
```

### Pool Configuration Overview

| Setting | Example | Purpose |
|---|---:|---|
| Minimum Pool Size | 5 | Minimum maintained connections |
| Maximum Pool Size | 30 | Maximum concurrent pooled connections |
| Initial Pool Size | 5 | Initial connections created |
| Pool Prefill | Optional | Creates initial pool connections during startup |

**Benefits of connection pooling:**

- Reduces connection creation overhead.
- Improves application response time.
- Controls database connection usage.
- Supports concurrent application requests.
- Improves resource management.

> Pool sizes are examples, not universal recommendations. Tune them according to application concurrency, database capacity, and the total number of JBoss EAP server instances.

---

### 🔹 Task 7: Configure Connection Validation

Connection validation helps prevent applications from receiving stale or unusable database connections.

Enable background validation:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=background-validation,
    value=true
)
```

Configure validation frequency:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=background-validation-millis,
    value=60000
)
```

Configure a PostgreSQL validation query:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS/validation=valid-connection-checker:add(
    check-valid-connection-sql="SELECT 1"
)
```

**Validation benefits:**

- Detects invalid connections.
- Helps recover from database interruptions.
- Reduces application connection errors.
- Improves database connectivity reliability.

> Validation options and resource names depend on the JBoss EAP version. Use the supported validation mechanism for your installed release.

---

### 🔹 Task 8: Configure Timeout Settings

Timeout configuration helps prevent applications from waiting indefinitely for database connections or responses.

Example blocking timeout:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=blocking-timeout-wait-millis,
    value=30000
)
```

Configure an idle timeout:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=idle-timeout-minutes,
    value=5
)
```

Configure query timeout if supported by your driver and EAP version:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=query-timeout,
    value=60
)
```

### Timeout Overview

| Setting | Example | Purpose |
|---|---:|---|
| Blocking Timeout | 30 seconds | Maximum time to wait for a pool connection |
| Idle Timeout | 5 minutes | Controls removal of idle connections |
| Query Timeout | 60 seconds | Limits SQL query execution time |
| Background Validation | 60 seconds | Connection validation interval |

---

### 🔹 Task 9: Test the Data Source Connection

Test the PostgreSQL connection through the JBoss EAP management CLI:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:test-connection-in-pool
```

A successful result confirms that the configured data source can obtain a database connection.

Inspect the complete configuration:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:read-resource(
    recursive=true
)
```

If the command fails, check:

- PostgreSQL service status.
- Database network connectivity.
- JDBC driver registration.
- Database credentials.
- Database permissions.
- Firewall rules.
- JDBC connection URL.

---

### 🔹 Task 10: Deploy and Test a Java Application

Deploy an application that uses the configured data source.

Example deployment:

```bash
$JBOSS_HOME/bin/jboss-cli.sh --connect \
  --command="deploy database-app.war"
```

The application should reference the configured JNDI name:

```text
java:/jdbc/PostgreSQLDS
```

Example Java database connection:

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.Statement;
import javax.naming.InitialContext;
import javax.sql.DataSource;

public class DatabaseTest {

    public static void main(String[] args) throws Exception {

        InitialContext context = new InitialContext();

        DataSource dataSource =
            (DataSource) context.lookup("java:/jdbc/PostgreSQLDS");

        try (Connection connection = dataSource.getConnection();
             Statement statement = connection.createStatement();
             ResultSet resultSet =
                 statement.executeQuery("SELECT * FROM employees")) {

            while (resultSet.next()) {
                System.out.println(
                    resultSet.getInt("id") + " " +
                    resultSet.getString("name") + " " +
                    resultSet.getString("department")
                );
            }
        }

        context.close();
    }
}
```

> This is a simplified standalone-style example. In an enterprise Java web application, database access is normally performed through application-managed components such as servlets, CDI beans, or services. Modern Jakarta EE applications may require `jakarta.*` imports instead of `javax.*`.

Verify that the application can:

- Look up the JNDI data source.
- Obtain a database connection.
- Execute SQL queries.
- Retrieve database records.
- Return connections to the pool.

---

## 🔍 Monitoring and Verification

Monitor the data source using JBoss EAP management operations.

Check the data source runtime metrics:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS/statistics=pool:read-resource(
    include-runtime=true
)
```

Enable statistics if required:

```bash
/profile=full/subsystem=datasources/data-source=PostgreSQLDS:write-attribute(
    name=statistics-enabled,
    value=true
)
```

Check server logs:

```bash
tail -f $JBOSS_HOME/domain/servers/<server-name>/log/server.log
```

### Important Pool Metrics

| Metric | Description |
|---|---|
| Active Count | Currently active database connections |
| Available Count | Available connections in the pool |
| In Use Count | Connections currently being used |
| Created Count | Total connections created |
| Max Used Count | Highest observed concurrent usage |
| Timed Out | Connection requests that timed out |

Monitoring these metrics helps identify connection leaks, pool exhaustion, and database performance bottlenecks.

---

## 🛠️ Troubleshooting Guide

| Problem | Possible Cause | Recommended Solution |
|---|---|---|
| Connection refused | PostgreSQL unavailable or incorrect port | Verify database service and network access |
| JDBC driver not found | Driver not registered correctly | Check driver module or deployment |
| Authentication failed | Incorrect database credentials | Verify username and password |
| Data source unavailable | Incorrect configuration or disabled resource | Inspect data source settings |
| Connection pool exhausted | Maximum pool size reached | Investigate long-running transactions and tune pool size |
| Connection timeout | Database overloaded or network issue | Check database performance and timeout settings |
| Application deployment failure | Incorrect JNDI reference | Verify application data source lookup |
| Stale connections | Connection validation not configured | Review validation settings |
| SQL permission denied | Insufficient database privileges | Grant appropriate PostgreSQL permissions |

### Useful Diagnostic Commands

Check PostgreSQL:

```bash
sudo systemctl status postgresql
```

Check PostgreSQL port:

```bash
ss -tulnp | grep 5432
```

Test database connectivity:

```bash
psql -h 192.168.1.100 \
     -U app_user \
     -d enterprise_db
```

Connect to JBoss CLI:

```bash
$JBOSS_HOME/bin/jboss-cli.sh --connect
```

Monitor domain server logs:

```bash
tail -f $JBOSS_HOME/domain/servers/<server-name>/log/server.log
```

---

## 🔐 Production Best Practices

For production JBoss EAP environments, follow these recommendations:

- Use dedicated database accounts for applications.
- Store database credentials securely using Elytron credential stores.
- Avoid hardcoding passwords in configuration scripts.
- Configure appropriate minimum and maximum pool sizes.
- Enable connection validation where appropriate.
- Monitor active connections and pool utilization.
- Configure suitable connection and query timeouts.
- Use encrypted database connections where required.
- Monitor PostgreSQL resource utilization.
- Investigate connection leaks and long-running transactions.
- Test database failover and recovery procedures.
- Avoid configuring connection pools beyond database capacity.

---

## 🌍 Real-World Enterprise Applications

### 🏢 Enterprise Java Applications
Data sources allow enterprise applications to communicate with relational databases through standardized JDBC interfaces.

### 🛒 E-Commerce Platforms
Applications use PostgreSQL to store customer information, orders, payments, and product data.

### 💳 Financial Systems
Connection pooling helps applications efficiently manage database connections during transaction processing.

### ☁️ Cloud Applications
JBoss EAP data sources provide database connectivity for enterprise workloads deployed in cloud and hybrid environments.

### 📊 Business Applications
Applications can retrieve, update, and analyze business data stored in PostgreSQL.

---

## 🧠 Skills Gained

Through this hands-on lab, I developed practical knowledge of:

- JBoss EAP domain mode administration.
- PostgreSQL database integration.
- JDBC driver installation and registration.
- Non-XA data source configuration.
- JNDI resource management.
- Connection pooling and optimization.
- Database connection validation.
- Connection and query timeout management.
- Java application database integration.
- JBoss CLI administration.
- Data source runtime monitoring.
- Database connectivity troubleshooting.

---

## 🏆 Certification Relevance

These practical skills support preparation for the:

**Red Hat Certified Specialist in Enterprise Application Server Administration**

Data source configuration, JDBC driver management, database connectivity, connection pooling, and application deployment are important administration skills for managing enterprise JBoss EAP environments.

---

## 🚀 Next Steps

To expand your database administration and enterprise application server knowledge, explore:

1. **XA Data Sources:** Configure distributed database transactions.
2. **JTA Transactions:** Understand transaction management in enterprise Java applications.
3. **Connection Pool Optimization:** Tune pool sizing based on real workload metrics.
4. **Database High Availability:** Integrate PostgreSQL replication and failover.
5. **Database Security:** Configure encrypted database connections and secure credentials.
6. **Connection Leak Detection:** Identify and troubleshoot connections that are not properly returned to the pool.
7. **Performance Monitoring:** Monitor JDBC pool metrics and PostgreSQL query performance.
8. **Domain Mode Administration:** Manage data sources across multiple server groups and managed servers.

---

## 📚 Conclusion

In this lab, I successfully configured a PostgreSQL non-XA data source in JBoss EAP domain mode and established database connectivity for enterprise Java applications.

I configured the PostgreSQL JDBC driver, created and managed the data source, implemented connection pooling, and explored validation, timeout settings, and performance optimization.

I also deployed and tested a Java application to verify database connectivity and gained practical experience using JBoss CLI for data source administration and troubleshooting.

Proper data source configuration is essential for application performance, resource management, scalability, and production stability. These skills provide a strong foundation for managing enterprise database connectivity and preparing for the Red Hat Certified Specialist in Enterprise Application Server Administration certification.

---

## 👨‍💻 Author

**Hafiz Muhammad Salman**

Cloud DevOps Engineer | Linux Administrator | AWS & Azure Cloud

- 🌐 **GitHub:** [msalman199](https://github.com/msalman199)
- 💼 **LinkedIn:** [Muhammad Salman](https://www.linkedin.com/in/muhammad-salman-519359350/)

---

## 🏷️ Tags

`JBoss EAP` `Red Hat` `PostgreSQL` `JDBC` `Data Source` `Non-XA` `Domain Mode` `Connection Pooling` `Database Administration` `Java` `JNDI` `JTA` `Enterprise Applications` `JBoss CLI` `Linux Administration` `Cloud DevOps`

---

⭐ **If you find this repository useful, don't forget to give it a star!**

**Keep Learning | Keep Practicing | Keep Building!** 🚀
