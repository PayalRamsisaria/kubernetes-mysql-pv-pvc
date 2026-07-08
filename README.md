# Kubernetes MySQL Persistent Volume (PV) & Persistent Volume Claim (PVC)

## 📌 Project Overview

This project demonstrates how to run a MySQL database on Kubernetes using a **Persistent Volume (PV)** and a **Persistent Volume Claim (PVC)** to ensure that database data survives pod recreation.

The project was implemented on a **Kind (Kubernetes in Docker)** cluster with **1 Control Plane and 3 Worker Nodes**.

---

# 🎯 Objectives

* Create a multi-node Kubernetes cluster using Kind.
* Deploy MySQL using a Kubernetes Deployment.
* Create a static Persistent Volume (PV).
* Bind the PV using a Persistent Volume Claim (PVC).
* Mount the PVC inside the MySQL container.
* Store employee records inside MySQL.
* Delete the MySQL pod.
* Verify whether the data persists after Kubernetes recreates the pod.
* Understand the limitations of `hostPath` storage.

---

# 🏗️ Project Architecture

```
                Kubernetes Cluster
────────────────────────────────────────────

        Control Plane
               │
────────────────────────────────────────────
 Worker-1     Worker-2      Worker-3
                  │
          /mnt/mysql-data
                  │
        Persistent Volume (PV)
                  │
       Persistent Volume Claim (PVC)
                  │
         MySQL Deployment
                  │
         MySQL Container
                  │
         /var/lib/mysql
```

---

# 📂 Project Structure

```
kubernetes-mysql-pv-pvc/
│
├── kind-config.yaml
├── README.md
├── screenshots/
│
└── k8s/
    ├── namespace.yaml
    ├── mysql-pv.yaml
    ├── mysql-pvc.yaml
    ├── mysql-deployment.yaml
    └── mysql-service.yaml
```

---

# ⚙️ Technologies Used

* Kubernetes
* Kind
* Docker
* MySQL 8.0
* YAML
* kubectl

---

# 🚀 Implementation Steps

1. Created a 4-node Kind cluster.
2. Created the `mysql-demo` namespace.
3. Created a static Persistent Volume using `hostPath`.
4. Created a Persistent Volume Claim.
5. Deployed MySQL.
6. Mounted the PVC at `/var/lib/mysql`.
7. Created the `employee` table.
8. Inserted sample employee records.
9. Deleted the MySQL pod.
10. Verified that the data still existed after pod recreation.

---

# 🧪 Testing Performed

## Test 1

Created Employee table.

```
CREATE TABLE employee(
id INT PRIMARY KEY,
name VARCHAR(50),
department VARCHAR(50)
);
```

---

## Test 2

Inserted records.

```
INSERT INTO employee VALUES
(1,'Payal','IT'),
(2,'Rahul','HR'),
(3,'Amit','Finance');
```

---

## Test 3

Deleted the MySQL Pod.

```
kubectl delete pod <pod-name> -n mysql-demo
```

---

## Test 4

Verified data after pod recreation.

```
SELECT * FROM employee;
```

Result:

```
+----+-------+------------+
| id | name  | department |
+----+-------+------------+
| 1  | Payal | IT         |
| 2  | Rahul | HR         |
| 3  | Amit  | Finance    |
+----+-------+------------+
```

✅ Data persisted successfully.

---

# ⚠️ Challenges Faced & Resolutions

## 1. Unable to connect to Kubernetes

### Error

```
The connection to the server localhost:8080 was refused
```

### Cause

The Kind cluster had been deleted, so `kubectl` had no running Kubernetes API server to connect to.

### Resolution

* Recreated the Kind cluster.
* Verified it using:

```
kubectl cluster-info
kubectl get nodes
```

---

## 2. Applying all YAML files together failed

### Error

```
no matches for kind "Cluster"
```

### Cause

`kind-config.yaml` was kept inside the `k8s` directory and executed with:

```
kubectl apply -f .
```

`kind-config.yaml` is **not** a Kubernetes resource.

### Resolution

Moved `kind-config.yaml` outside the `k8s` folder and used it only while creating the Kind cluster.

---

## 3. PVC remained in Pending state

### Cause

The PVC requested the default StorageClass (`standard`), while the manually created PV had no matching StorageClass.

### Resolution

Configured both PV and PVC with:

```
storageClassName: manual
```

and explicitly bound the PVC using:

```
volumeName: mysql-pv
```

---

## 4. MySQL data disappeared after deleting the pod

### Cause

The recreated pod was scheduled onto a different worker node.

Since `hostPath` stores data on the local filesystem of a worker node, the new pod mounted an empty directory.

### Resolution

Added a node label:

```
kubectl label node <worker-node> disk=mysql
```

Configured the Deployment with:

```
nodeSelector:
  disk: mysql
```

This ensured the pod was recreated on the same worker node and reused the same `hostPath`.

---

## 5. Confusion between Host Machine, Worker Node and Pod

### Learning

Initially, it was confusing to understand where the Persistent Volume actually existed.

Finally, it became clear that:

* Windows laptop is the physical host.
* Kind Worker Node is a Docker container acting as a Kubernetes node.
* `hostPath` refers to the worker node's filesystem.
* MySQL only sees `/var/lib/mysql`, while Kubernetes maps it to `/mnt/mysql-data` on the worker node.

---

## 6. Running kubectl inside a Worker Node

### Error

```
The connection to the server localhost:8080 was refused
```

### Cause

Attempted to run `kubectl` inside the worker node container.

### Resolution

Used:

* `docker exec` only for inspecting the worker node filesystem.
* `kubectl` only from the Windows host where the Kubernetes configuration exists.

---

# 📚 Key Learnings

* Difference between PV and PVC.
* Static provisioning using `hostPath`.
* Importance of mounting storage at the application's data directory.
* How Kubernetes recreates pods using Deployments.
* Why `hostPath` is suitable for learning but not for production.
* How node scheduling affects local persistent storage.
* Difference between a physical host, Kubernetes worker node, and pod filesystem.


---

# 👨‍💻 Author

**Payal Ramsisaria**

This project was created as part of hands-on Kubernetes learning to understand persistent storage concepts through practical implementation and troubleshooting.
