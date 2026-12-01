> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/llms.txt).

# System requirements

The Operator is validated for deployment on Kubernetes, GKE and EKS clusters. The Operator is cloud native and storage agnostic, working with a wide variety of storage classes, hostPath, and NFS.

## Supported versions

The Operator 3.2.0 is developed and tested with:

## Supported platforms

The following platforms were tested and are officially supported by the Operator 3.2.0:

Other Kubernetes platforms may also work but have not been tested.

## Huge pages

We strongly recommend [enabling huge pages](https://kubernetes.io/docs/tasks/manage-hugepages/scheduling-hugepages/) on worker nodes for better stability and performance.

## Installation guidelines

Choose how you wish to install Percona Operator for PostgreSQL:

- [with Helm](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/helm.html)
- [with `kubectl`](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/kubectl.html)
- [on Minikube](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/minikube.html)
- [on Google Kubernetes Engine (GKE)](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/gke.html)
- [on Amazon Elastic Kubernetes Service (AWS EKS)](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/eks.html)
- [on Azure Kubernetes Service (AKS)](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/aks.html)
- [in a general Kubernetes-based environment](https://docs.percona.com/percona-operator-for-postgresql/3.2.0/kubernetes.html)
