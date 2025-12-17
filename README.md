- **IRSA (IAM Roles for Service Accounts)**: SA `p10-sec/sa-p10` annotated with the role.
- **External Secrets Operator (ESO)** syncing from **AWS Secrets Manager (ASM)** into K8s.
- **Proof**: `ExternalSecret` **SecretSynced=True** and K8s **Secret app-db** materialized.
## 🌍 Environment
- **Account ID:** 399717050894
- **Region:** us-east-2
- **Cluster:** p10-eks
- **Namespace:** p10-sec
- **ServiceAccount:** sa-p10
- **Role:** p10-irsa-sa-role
## 🧩 Key Artifacts
- `k8s/01-serviceaccount.yaml` — SA with `eks.amazonaws.com/role-arn` annotation.
- `k8s/02-secretstore.yaml` — `SecretStore` (provider: Secrets Manager).
- `k8s/03-externalsecret.yaml` — `ExternalSecret` → K8s `Secret app-db`.
## 🧪 Verifications
```bash
# SA has role annotation
kubectl -n p10-sec get sa sa-p10 -o yaml | grep -E "name: sa-p10|eks.amazonaws.com/role-arn"

# ESO CRDs present
kubectl get crd | egrep 'secretstores|externalsecrets'

# Store validated
kubectl -n p10-sec describe secretstore aws-secrets | sed -n '1,120p'

# ExternalSecret & Secret
kubectl -n p10-sec get externalsecret,secret
kubectl -n p10-sec describe externalsecret app-db | sed -n '1,120p'
kubectl -n p10-sec describe secret app-db | sed -n '1,40p'
