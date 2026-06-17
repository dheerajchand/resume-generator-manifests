# resume-generator-manifests

Kubernetes manifests for the resume generator Django app, deployed to the cyberpower microk8s cluster at `resume.dheerajchand.com`.

## Architecture

```
DreamHost DNS (A record) → cyberpower:443 → Traefik IngressRoute → K8s Service → Pod (Gunicorn :8080)
                                              cert-manager (Let's Encrypt)
```

## Bootstrap

### 1. Create namespace + secrets

```bash
kubectl create namespace resume-generator

kubectl -n resume-generator create secret generic resume-generator-postgres \
  --from-literal=SQL_PASSWORD='<db password>'

kubectl -n resume-generator create secret generic resume-generator-admin \
  --from-literal=ADMIN_USERNAME='dheeraj' \
  --from-literal=ADMIN_EMAIL='dheeraj.chand@gmail.com' \
  --from-literal=ADMIN_PASSWORD='<admin password>'

kubectl -n resume-generator create secret generic resume-generator-secrets \
  --from-literal=RESEND_API_KEY='re_...'
```

### 2. Register with ArgoCD

```bash
kubectl apply -f argocd/application.yaml
```

### 3. Apply Tekton pipeline + triggers

```bash
kubectl apply -f tekton/
```

### 4. Configure GitHub webhook

Point `dheerajchand/resume_generator` webhook at:
```
https://resume-generator.webhook.elect.info
```
Events: push only.

## Secret shape reference

See `base/secret-*.yaml.example` files for the expected key names.
