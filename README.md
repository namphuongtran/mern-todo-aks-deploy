# MERN Todo Deployment on AKS

Helm charts and Kubernetes manifests that deploy the MERN todo app and MongoDB to AKS, with an Azure DevOps pipeline.

**Stack:** Helm, Kubernetes, AKS, Azure DevOps  
**Status:** Old learning project, no longer maintained.

## Secrets

`deploy/sqldb.yaml` needs two secrets. Create them before you apply it:

```sh
kubectl create namespace sqlserver-dev
kubectl create secret generic azure-secret --namespace sqlserver-dev \
  --from-literal=azurestorageaccountname=<account> \
  --from-literal=azurestorageaccountkey=<key>
kubectl create secret generic mssql-secret --namespace sqlserver-dev \
  --from-literal=sa-password=<password>
```

## Related repositories

- [azure-aks-terraform](https://github.com/namphuongtran/azure-aks-terraform): the AKS cluster
- [mern-todo-app](https://github.com/namphuongtran/mern-todo-app): the app and its images
