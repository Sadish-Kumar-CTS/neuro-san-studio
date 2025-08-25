# Kubernetes Deployment Guide

## Prerequisites
- AWS CLI configured with appropriate profile
- kubectl configured for EKS cluster
- Access to Route 53 for DNS management

## 1. Create Namespace

```bash
kubectl create namespace neuro-san-dev
```

## 2. SSL Certificate Setup

### Create Certificate in AWS ACM
```bash
aws acm request-certificate \
  --domain-name neuro-san.dev.evolution.ml \
  --validation-method DNS \
  --region us-west-2 \
  --profile GenAIAdmin
```

### Get DNS Validation Records
```bash
aws acm describe-certificate \
  --certificate-arn <CERTIFICATE_ARN> \
  --region us-west-2 \
  --profile GenAIAdmin
```

### Add DNS Validation Record in Route 53
1. Go to AWS Console → Route 53 → Hosted zones
2. Click on `dev.evolution.ml` hosted zone
3. Click "Create record"
4. Fill in:
   - **Record name**: `_<validation_hash>.neuro-san`
   - **Record type**: `CNAME`
   - **Value**: `<validation_value>.acm-validations.aws`
   - **TTL**: `300`
5. Click "Create records"

### Verify Certificate Status
```bash
aws acm describe-certificate \
  --certificate-arn <CERTIFICATE_ARN> \
  --region us-west-2 \
  --profile GenAIAdmin
```
Wait for `"Status": "ISSUED"`

## 3. Create ECR Secret for Image Pulling

```bash
kubectl create secret docker-registry ecr-secret \
  --docker-server=876092575456.dkr.ecr.us-west-2.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region us-west-2 --profile GenAIAdmin) \
  -n neuro-san-dev
```

## 4. Configuration Files

### secrets.yaml
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: neuro-san-secrets
  namespace: neuro-san-dev
type: Opaque
data:
  # Base64 encoded values
  openai-api-key: "<base64_encoded_openai_key>"
  aws-access-key-id: "<base64_encoded_aws_key>"
  aws-secret-access-key: "<base64_encoded_aws_secret>"
  aws-region: "<base64_encoded_region>"
  usage-db-user: "<base64_encoded_db_user>"
  usage-db-pass: "<base64_encoded_db_pass>"
  usage-db-host: "<base64_encoded_db_host>"
  usage-db-port: "<base64_encoded_db_port>"
  usage-db-name: "<base64_encoded_db_name>"
```

### service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: neuro-san-svc
  namespace: neuro-san-dev
  labels:
    app: neuro-san
spec:
  selector:
    app: neuro-san
  ports:
  - name: http
    port: 8080
    targetPort: 8080
    protocol: TCP
  - name: grpc
    port: 30011
    targetPort: 30011
    protocol: TCP
  type: LoadBalancer
```

### deployment.yaml
Key configurations:
- **Namespace**: `neuro-san-dev`
- **Image**: Use specific tag or latest
- **imagePullSecrets**: `ecr-secret`
- **Environment variables**: Reference `neuro-san-secrets`

### ingress.yaml
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: neuro-san
  namespace: neuro-san-dev
  annotations:
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-west-2:876092575456:certificate/<CERT_ID>
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    external-dns.alpha.kubernetes.io/hostname: neuro-san.dev.evolution.ml
spec:
  ingressClassName: alb
  rules:
  - host: neuro-san.dev.evolution.ml
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: neuro-san-svc
            port:
              number: 8080
```

## 5. Deployment Commands

```bash
# Apply all configurations
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/ingress.yaml

# Verify deployment
kubectl get pods -n neuro-san-dev
kubectl get ingress -n neuro-san-dev
kubectl get service -n neuro-san-dev
```

## 6. Troubleshooting

### Check Pod Status
```bash
kubectl describe pod <pod-name> -n neuro-san-dev
```

### Check Ingress Events
```bash
kubectl describe ingress neuro-san -n neuro-san-dev
```

### Common Issues
1. **ImagePullBackOff**: Check ECR secret and image tag
2. **CreateContainerConfigError**: Check if secrets exist
3. **Certificate not found**: Verify certificate ARN and region
4. **Service port mismatch**: Ensure service and ingress ports match

## 7. Access Application

Once deployed successfully:
- **HTTPS**: `https://neuro-san.dev.evolution.ml`
- **HTTP**: `http://neuro-san.dev.evolution.ml` (redirects to HTTPS)

## 8. CI/CD Integration

The deployment integrates with GitHub Actions:
1. Code push triggers build
2. Docker image pushed to ECR
3. Kustomization updated with new image tag
4. ArgoCD syncs changes automatically