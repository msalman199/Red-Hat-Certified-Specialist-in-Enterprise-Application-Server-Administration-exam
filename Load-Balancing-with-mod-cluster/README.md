<div align="center">

# ⚖️ Load Balancing with Apache HTTPD & mod_cluster for WildFly

### Automatic Load Balancing, Failover & Cluster Monitoring

![Apache HTTPD](https://img.shields.io/badge/Apache%20HTTPD-D22128?style=for-the-badge&logo=apache&logoColor=white)
![WildFly](https://img.shields.io/badge/WildFly-FF6600?style=for-the-badge&logo=redhat&logoColor=white)
![mod_cluster](https://img.shields.io/badge/mod__cluster-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Load Balancing](https://img.shields.io/badge/Load%20Balancing-0078D4?style=for-the-badge&logo=nginx&logoColor=white)
![High Availability](https://img.shields.io/badge/High%20Availability-2E8B57?style=for-the-badge&logo=linux&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red%20Hat-Certified%20Specialist-EE0000?style=for-the-badge&logo=redhat&logoColor=white)

</div>

---

## 📑 Table of Contents

- [📖 Overview](#-overview)
- [🏆 Key Accomplishments](#-key-accomplishments)
- [🔑 Key Concepts](#-key-concepts)
- [💡 Why This Matters](#-why-this-matters)
- [🌍 Real-World Applications](#-real-world-applications)
- [🎓 Certification Alignment](#-certification-alignment)
- [✅ Conclusion](#-conclusion)

---

## 📖 Overview

This lab walks through building a **dynamic load-balancing architecture** in which **Apache HTTPD** acts as the front-end load balancer using **mod_cluster**, and multiple **WildFly** application server instances automatically register themselves with it. Instead of manually listing backend servers, the cluster discovers, balances, and recovers on its own.

> 🧪 **Lab Focus:** mod_cluster installation, Apache load balancer configuration, multi-instance WildFly setup, automatic load balancing, failover testing, and cluster health monitoring.

---

## 🏆 Key Accomplishments

### 1️⃣ Installed and Configured Apache HTTPD with mod_cluster 🔧

You learned how to compile and install the mod_cluster modules, configure Apache to act as a load balancer, and set up the **Mod Cluster Management Protocol (MCMP)** for communication with application servers.

### 2️⃣ Set Up Multiple WildFly Instances 🖥️

You configured two WildFly application server instances with **different port offsets** and enabled the **mod_cluster subsystem** so each instance automatically registers with the Apache load balancer.

### 3️⃣ Implemented Automatic Load Balancing 🔄

You witnessed how mod_cluster automatically distributes incoming requests across available application server instances **without manual configuration of backend servers**.

### 4️⃣ Tested Failover Capabilities 🛡️

You verified that when one application server fails, traffic is automatically redirected to healthy instances, ensuring high availability.

### 5️⃣ Monitored Cluster Health 📊

You learned how to use the **mod_cluster manager interface** to monitor cluster status, node health, and load distribution statistics.

---

## 🔑 Key Concepts

| 🧩 Concept | 📝 Description |
|-----------|----------------|
| **MCMP (Mod Cluster Management Protocol)** | Enables dynamic registration and health monitoring of application servers |
| **Session Affinity** | Ensures user sessions stick to the same server when needed |
| **Load Metrics** | CPU, memory, and connection-based load balancing algorithms |
| **Automatic Discovery** | Application servers automatically register with the load balancer using multicast |
| **Port Offset** | Allows multiple WildFly instances to run side by side with distinct ports |
| **mod_cluster Subsystem** | WildFly component that registers the instance with the Apache load balancer |
| **mod_cluster Manager Interface** | Web interface for viewing cluster status, node health, and load distribution |

---

## 💡 Why This Matters

| 🎯 Benefit | 📝 Explanation |
|-----------|----------------|
| 🟢 **High Availability** | mod_cluster provides automatic failover, ensuring your applications remain available even when individual servers fail |
| 📈 **Scalability** | You can easily add or remove application server instances without reconfiguring the load balancer |
| ⚡ **Performance** | Intelligent load balancing based on real-time server metrics improves overall application performance |
| 🏢 **Enterprise Ready** | This setup is production-ready and commonly used in enterprise environments running JBoss/WildFly applications |

---

## 🌍 Real-World Applications

- 🏢 Enterprise environments running **JBoss/WildFly** applications
- 🔁 Production deployments requiring automatic failover and high availability
- 📈 Environments where application server instances are added or removed without reconfiguring the load balancer
- ⚙️ Real-time, metrics-driven load distribution using open-source technologies

---

## 🎓 Certification Alignment

This knowledge prepares you for the **Red Hat Certified Specialist in Enterprise Application Server Administration** exam and real-world enterprise application deployment scenarios.

---

## ✅ Conclusion

In this lab, you installed and configured Apache HTTPD with mod_cluster, set up multiple WildFly instances that automatically register with the load balancer, implemented automatic load balancing, tested failover, and monitored cluster health through the mod_cluster manager interface. You now understand how to implement robust, scalable load balancing solutions using open-source technologies.

---

<div align="center">

![Al Nafi](https://img.shields.io/badge/Al%20Nafi-Cybersecurity%20Education-0A66C2?style=for-the-badge&logo=academia&logoColor=white)

**Made with ❤️ by Al Nafi**

</div>
