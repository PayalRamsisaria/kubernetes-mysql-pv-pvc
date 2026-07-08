# Kubernetes MySQL PV & PVC - Commands Reference

This document contains all the commands used while implementing this project along with a brief explanation.

---

# 1. Create Kind Cluster

```bash
kind create cluster --name devops-cluster --config kind-config.yaml
```

Creates a Kubernetes cluster with one control plane and multiple worker nodes.

---

# 2. Verify Cluster

```bash
kubectl cluster-info
```

Checks whether the Kubernetes API server is running.

```bash
kubectl get nodes
```

Lists all nodes in the cluster.

```bash
kubectl get nodes -o wide
```

Displays node details with additional information.

---

# 3. Create Namespace

```bash
kubectl apply -f namespace.yaml
```

Creates the `mysql-demo` namespace.

```bash
kubectl get ns
```

Lists all namespaces.

---

# 4. Create Persistent Volume

```bash
kubectl apply -f mysql-pv.yaml
```

Creates a static Persistent Volume.

```bash
kubectl get pv
```

Displays all Persistent Volumes.

```bash
kubectl describe pv mysql-pv
```

Shows detailed information about the PV.

---

# 5. Create Persistent Volume Claim

```bash
kubectl apply -f mysql-pvc.yaml
```

Creates the Persistent Volume Claim.

```bash
kubectl get pvc -n mysql-demo
```

Lists PVCs in the namespace.

```bash
kubectl describe pvc mysql-pvc -n mysql-demo
```

Displays detailed PVC information.

---

# 6. Deploy MySQL

```bash
kubectl apply -f mysql-deployment.yaml
```

Deploys the MySQL application.

```bash
kubectl get deployment -n mysql-demo
```

Displays Deployment status.

---

# 7. Create Service

```bash
kubectl apply -f mysql-service.yaml
```

Creates the ClusterIP service for MySQL.

```bash
kubectl get svc -n mysql-demo
```

Lists Kubernetes Services.

---

# 8. Monitor Pods

```bash
kubectl get pods -n mysql-demo
```

Lists all pods.

```bash
kubectl get pods -n mysql-demo -o wide
```

Displays the worker node where the pod is running.

```bash
kubectl describe pod <pod-name> -n mysql-demo
```

Shows detailed pod information.

```bash
kubectl get pods -n mysql-demo -w
```

Watches pod status changes in real time.

---

# 9. Enter MySQL Pod

```bash
kubectl exec -it <pod-name> -n mysql-demo -- bash
```

Opens a shell inside the MySQL container.

---

# 10. Login to MySQL

```bash
mysql -uroot -proot123
```

Logs into the MySQL server.

---

# 11. Database Operations

```sql
USE company;
```

Selects the database.

```sql
SHOW TABLES;
```

Lists all tables.

```sql
CREATE TABLE employee(
id INT PRIMARY KEY,
name VARCHAR(50),
department VARCHAR(50)
);
```

Creates the employee table.

```sql
INSERT INTO employee VALUES
(1,'Payal','IT'),
(2,'Rahul','HR'),
(3,'Amit','Finance');
```

Inserts sample employee data.

```sql
SELECT * FROM employee;
```

Displays all employee records.

```sql
DROP TABLE employee;
```

Deletes the employee table.

---

# 12. Delete Pod

```bash
kubectl delete pod <pod-name> -n mysql-demo
```

Deletes the pod to test persistent storage.

---

# 13. Verify Data Persistence

```sql
SELECT * FROM employee;
```

Checks whether data still exists after pod recreation.

---

# 14. Label Worker Node

```bash
kubectl label node devops-cluster-worker2 disk=mysql
```

Labels the worker node for scheduling MySQL.

```bash
kubectl get nodes --show-labels
```

Displays node labels.

---

# 15. Inspect Worker Node

```bash
docker ps
```

Lists Kind node containers.

```bash
docker exec -it devops-cluster-worker2 bash
```

Opens the worker node container.

```bash
ls -l /mnt/mysql-data
```

Checks the hostPath storage directory.

```bash
exit
```

Exits the worker node container.

---

# 16. Troubleshooting Commands

```bash
kubectl logs <pod-name> -n mysql-demo
```

Displays application logs.

```bash
kubectl describe pod <pod-name> -n mysql-demo
```

Shows pod events and scheduling information.

```bash
kubectl get events -n mysql-demo
```

Displays namespace events.

---

# 17. Apply All Resources

```bash
kubectl apply -f .
```

Applies all Kubernetes manifests inside the current directory.

---

# 18. Delete All Resources

```bash
kubectl delete -f .
```

Deletes all Kubernetes resources defined in the manifests.

---

# 19. Delete Kind Cluster

```bash
kind delete cluster --name devops-cluster
```

Deletes the entire Kubernetes cluster.
