# Source: vote-app/templates/db-secret.yaml

apiVersion: v1
kind: Secret
metadata:
name: db-secret
labels:
app: vote-app
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
type: Opaque
stringData:
POSTGRES_USER: postgres
POSTGRES_PASSWORD: postgres

---

# Source: vote-app/templates/postgres-health-configmap.yaml

apiVersion: v1
kind: ConfigMap
metadata:
name: postgres-health
labels:
app: vote-app
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
data:
healthcheck.sh: |
#!/bin/sh
pg_isready -U $POSTGRES_USER -d $POSTGRES_DB -h 127.0.0.1
exit $?

---

# Source: vote-app/templates/redis-health-configmap.yaml

apiVersion: v1
kind: ConfigMap
metadata:
name: redis-health
labels:
app: vote-app
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
data:
healthcheck.sh: |
#!/bin/sh
redis-cli ping
exit $?

---

# Source: vote-app/templates/vote-configmap.yaml

apiVersion: v1
kind: ConfigMap
metadata:
name: vote-config
labels:
app: vote-app
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
data:
OPTION_A: "Cats"
OPTION_B: "Dogs"

---

# Source: vote-app/templates/postgres-pvc.yaml

apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: postgres-pvc
labels:
app: vote-app
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
accessModes: - ReadWriteOnce
resources:
requests:
storage: 2Gi
storageClassName: default

---

# Source: vote-app/templates/postgres-service.yaml

apiVersion: v1
kind: Service
metadata:
name: db
labels:
app: db
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
selector:
app: db
ports: - port: 5432
targetPort: 5432

---

# Source: vote-app/templates/redis-service.yaml

apiVersion: v1
kind: Service
metadata:
name: redis
labels:
app: redis
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
selector:
app: redis
ports: - port: 6379
targetPort: 6379

---

# Source: vote-app/templates/result-service.yaml

apiVersion: v1
kind: Service
metadata:
name: result
labels:
app: result
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
type: NodePort
selector:
app: result
ports: - port: 4000
targetPort: 4000
nodePort: 30081

---

# Source: vote-app/templates/vote-service.yaml

apiVersion: v1
kind: Service
metadata:
name: vote
labels:
app: vote
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
type: NodePort
selector:
app: vote
ports: - port: 80
targetPort: 80
nodePort: 30080

---

# Source: vote-app/templates/postgres-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
name: db
labels:
app: db
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
replicas: 1
selector:
matchLabels:
app: db
template:
metadata:
labels:
app: db
chart: vote-app-1.0.0
release: vote-staging
spec:
containers: - name: postgres
image: "01061875164/postgres15-alpine:v3"
ports: - containerPort: 5432
env: - name: POSTGRES_USER
valueFrom:
secretKeyRef:
name: db-secret
key: POSTGRES_USER - name: POSTGRES_PASSWORD
valueFrom:
secretKeyRef:
name: db-secret
key: POSTGRES_PASSWORD - name: POSTGRES_DB
value: "postgres" - name: PGDATA
value: /var/lib/postgresql/data/pgdata # مهم جداً: subdir داخل الـ PVC
volumeMounts: - name: data
mountPath: /var/lib/postgresql/data # mount على الفولدر الرئيسي - name: healthcheck
mountPath: /healthcheck.sh
subPath: healthcheck.sh
volumes: - name: data
persistentVolumeClaim:
claimName: postgres-pvc - name: healthcheck
configMap:
name: postgres-health

---

# Source: vote-app/templates/redis-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
name: redis
labels:
app: redis
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
replicas: 1
selector:
matchLabels:
app: redis
template:
metadata:
labels:
app: redis
chart: vote-app-1.0.0
release: vote-staging
spec:
containers: - name: redis
image: "01061875164/redis:v1"
ports: - containerPort: 6379
livenessProbe:
exec:
command: ["sh", "/healthcheck.sh"]
initialDelaySeconds: 10
periodSeconds: 5
readinessProbe:
exec:
command: ["sh", "/healthcheck.sh"]
initialDelaySeconds: 10
periodSeconds: 5
volumeMounts: - name: healthcheck
mountPath: /healthcheck.sh
subPath: healthcheck.sh
volumes: - name: healthcheck
configMap:
name: redis-health

---

# Source: vote-app/templates/result-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
name: result
labels:
app: result
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
replicas: 2
selector:
matchLabels:
app: result
template:
metadata:
labels:
app: result
chart: vote-app-1.0.0
release: vote-staging
spec:
containers: - name: result
image: "01061875164/result:v3"
ports: - containerPort: 4000
env: - name: PORT
value: "4000"

---

# Source: vote-app/templates/vote-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
name: vote
labels:
app: vote
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
replicas: 2
selector:
matchLabels:
app: vote
template:
metadata:
labels:
app: vote
chart: vote-app-1.0.0
release: vote-staging
spec:
containers: - name: vote
image: "01061875164/vote-app:v1"
ports: - containerPort: 80
env: - name: OPTION_A
valueFrom:
configMapKeyRef:
name: vote-config
key: OPTION_A - name: OPTION_B
valueFrom:
configMapKeyRef:
name: vote-config
key: OPTION_B

---

# Source: vote-app/templates/worker-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
name: worker
labels:
app: worker
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
spec:
replicas: 1
selector:
matchLabels:
app: worker
template:
metadata:
labels:
app: worker
chart: vote-app-1.0.0
release: vote-staging
spec:
containers: - name: worker
image: "01061875164/worker:v2"

---

# Source: vote-app/templates/ingress.yaml

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: vote-app-ingress
labels:
app: vote-app
chart: vote-app-1.0.0
release: vote-staging
heritage: Helm
annotations:
cert-manager.io/cluster-issuer: letsencrypt-staging
nginx.ingress.kubernetes.io/rewrite-target: /
spec:
ingressClassName: nginx
tls: - hosts: - "vote-staging.example.com"
secretName: vote-app-staging-tls
rules: - host: "vote-staging.example.com"
http:
paths: - path: /
pathType: Prefix
backend:
service:
name: vote
port:
number: 80 - path: /result
pathType: Prefix
backend:
service:
name: result
port:
number: 4000
