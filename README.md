# MySQL StatefulSet on Kubernetes

## 📌 Project Overview

This project demonstrates how to deploy MySQL on Kubernetes using a StatefulSet. It focuses on stable pod identities, persistent storage, Headless Services, ConfigMaps, and Secrets.

The deployment uses two MySQL replicas, with an individual PersistentVolumeClaim (PVC) for each pod.

**Important:** Each MySQL pod runs as an independent database instance. Database replication is not configured in this project.

## 🏗️ Architecture

```text
                 Kubernetes Cluster
                         |
                  Namespace: mysql
                         |
                 Headless Service
                    (Port 3306)
                         |
              MySQL StatefulSet
                  (2 Replicas)
                    /       \
                   /         \
          MySQL Pod-0       MySQL Pod-1
               |                 |
             PVC-0             PVC-1
             2Gi               2Gi
               |                 |
          Independent       Independent
           Database          Database

       ConfigMap + Secret
       (Environment Variables)
```

## 🛠️ Technologies Used

- Kubernetes
- MySQL 8.0
- StatefulSet
- Headless Service
- PersistentVolumeClaim (PVC)
- ConfigMap
- Secret
- YAML

## 📂 Project Structure

```text
mysql-statefulset-kubernetes/
│
├── mysql.yaml
├── secret-configmap.yaml
├── README.md
```

## ⚙️ Kubernetes Components

### 1. Namespace
Created a dedicated namespace named `mysql` to organize the database resources.

### 2. StatefulSet
- Deployed MySQL using a StatefulSet.
- Configured two replicas.
- Provided stable pod identities:
  - mysql-statefulset-0
  - mysql-statefulset-1

### 3. Headless Service
Created a Headless Service using `clusterIP: None` for stable network identities and DNS discovery.

### 4. Persistent Storage
Used `volumeClaimTemplates` to dynamically provision individual 2Gi PVCs for each MySQL pod.

### 5. ConfigMap
Stored non-sensitive database configuration separately from the application container.

### 6. Secret
Stored the MySQL root password using Kubernetes Secret.

## 🚀 Deployment

Apply the configuration files:

```bash
kubectl apply -f secret-configmap.yaml
kubectl apply -f mysql.yaml
```

Verify the resources:

```bash
kubectl get pods -n mysql
kubectl get svc -n mysql
kubectl get pvc -n mysql
kubectl get statefulset -n mysql
```

## 🗄️ Database Operations

Connect to the first MySQL pod:

```bash
kubectl exec -it mysql-statefulset-0 -n mysql -- mysql -uroot -p
```

Select the database:

```sql
USE devops_db;
```

Create an employees table:

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    role VARCHAR(50),
    salary INT
);
```

Insert sample records:

```sql
INSERT INTO employees (name, role, salary)
VALUES
('Girish', 'DevOps Engineer', 500000),
('Rahul', 'Cloud Engineer', 450000),
('Amit', 'Kubernetes Engineer', 600000);
```

Verify the records:

```sql
SHOW TABLES;
SELECT * FROM employees;
```

## 🔍 Testing and Validation

### Pod Identity

Verified that StatefulSet pods receive predictable names.

### Persistent Storage

Deleted and recreated a MySQL pod and verified that its existing data remained available through its PVC.

### Independent Database Instances

Created a table in `mysql-statefulset-0` and attempted to access it from `mysql-statefulset-1`.

Observed that the table was not available in the second pod because each replica has its own independent PVC and database instance.

This experiment demonstrates that StatefulSet does not automatically configure MySQL database replication.

## 📚 Key Learnings

- StatefulSet vs Deployment.
- Stable network identity using Headless Services.
- Persistent storage using PVCs.
- Dynamic volume provisioning using `volumeClaimTemplates`.
- Managing sensitive data using Secrets.
- Managing application configuration using ConfigMaps.
- Understanding independent database instances.
- Troubleshooting Kubernetes pod events and configuration errors.

## ⚠️ Important Note

This is a hands-on Kubernetes learning project, not a production-ready MySQL high-availability architecture.

For production database replication, additional MySQL replication configuration or a Kubernetes MySQL Operator is required.

## 👨‍💻 Author

**Girish Kumar Lohar**

BCA Graduate | DevOps Engineer Trainee | Cloud & DevOps Enthusiast

GitHub: [@girishdevps](https://github.com/girishdevps)
