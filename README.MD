#Pod
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers: 
  - name: nginx
    image: nginx:latest
    port:
    - conatinerPort: 80 

------------------------------------------------------
#Cluster-IP
apiVersion: v1
kind: Service
metadata: 
  name: nginx-service
spec:
  type: ClusterIP
  selector: 
    app: nginx
  ports:
  - port: 80
    targetPort: 80

--------------------------------------------------------------------
#NodePort
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80          # Service port inside the cluster
      targetPort: 80    # container port
      nodePort: 30080   # port opened on every node (30000-32767)

---------------------------------------------------------------------
#LoadBalancer
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080

--------------------------------------------------------------------------
#ReplicationController
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx-rc
spec:
  replicas: 3
  selector:
    app: nginx
  template:
    metadata:
      labels:
        app: nginx      # must match the selector
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80

-------------------------------------------------------------------------------
#ReplicaSet {withmultiple pods}
#pod.yml
apiVersion: v1
kind: Pod
metadata:
  name: pod-dev
  labels: {app: nginx, env: dev}
spec:
  containers:
    - {name: nginx, image: nginx:latest}
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-qa
  labels: {app: nginx, env: qa}
spec:
  containers:
    - {name: nginx, image: nginx:latest}
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-prod
  labels: {app: nginx, env: prod}
spec:
  containers:
    - {name: nginx, image: nginx:latest}

#rs.yml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 4
  selector:
    matchExpressions:
      - {key: app, operator: In, values: [nginx]}
      - {key: env, operator: In, values: [dev, qa]}
  template:
    metadata:
      labels:
        app: nginx
        env: dev        # must satisfy the selector
    spec:
      containers:
        - name: nginx
          image: nginx:latest

------------------------------------------------------------------------------
#DeploymentSet
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
      env: dev
  template:
    metadata:
      labels:
        app: nginx
        env: dev
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
          ports:
            - containerPort: 80

--------------------------------------------------------------------------------
#StatefulSet
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web-headless
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
          ports:
            - containerPort: 80
--------------------------------------------------------------------------------------
#DaemonSet
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-logger
spec:
  selector:
    matchLabels:
      app: node-logger
  template:
    metadata:
      labels:
        app: node-logger
    spec:
      containers:
        - name: logger
          image: busybox:1.36
          command: ["sh", "-c", "while true; do echo running on $NODE_NAME; sleep 10; done"]
          env:
            - name: NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
---------------------------------------------------------------------------------------
#PersistentVolume(PV) & PersistentVolumeClaim(PVC)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 1Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/k8s-data
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: manual    # must match the PV
  resources:
    requests:
      storage: 500Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: pv-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.28
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-pvc
--------------------------------------------------------------------------------------
#StorageClass
#Installing Rancher's local-path provisioner for practice
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml
kubectl get storageclass     # shows local-path

#As provisioner will create pv on its own, we don't need to write it, that's why we installed provisioner in above step
#sc.yml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-path
  resources:
    requests:
      storage: 500Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: sc-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.28
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: dynamic-pvc
-------------------------------------------------------------------------------------
#ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: dev
  index.html: |
    <h1>Hello from ConfigMap</h1>
---
apiVersion: v1
kind: Pod
metadata:
  name: cm-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.28
      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
  volumes:
    - name: html
      configMap:
        name: app-config
        items:
          - key: index.html
            path: index.html

#Secrets
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:               # write plain text; Kubernetes encodes it
  DB_USER: admin
  DB_PASSWORD: MyPass123  # practice value only
---
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.28
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_USER
      volumeMounts:
        - name: creds
          mountPath: /etc/creds
          readOnly: true
  volumes:
    - name: creds
      secret:
        secretName: app-secret

# kubectl apply -f secret.yml
# kubectl wait --for=condition=Ready pod/secret-pod
# kubectl exec secret-pod -- printenv DB_USER          # admin
# kubectl exec secret-pod -- cat /etc/creds/DB_PASSWORD

# See that it's only encoded

# bash
# kubectl get secret app-secret -o yaml
# kubectl get secret app-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
  
-----------------------------------------------------------------------------
#HorizontalPodAutoscaling(HPA)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo
spec:
  selector:
    matchLabels: {app: hpa-demo}
  template:
    metadata:
      labels: {app: hpa-demo}
    spec:
      containers:
        - name: web
          image: registry.k8s.io/hpa-example
          resources:
            requests: {cpu: 200m}
            limits: {cpu: 500m}
---
apiVersion: v1
kind: Service
metadata:
  name: hpa-demo
spec:
  selector: {app: hpa-demo}
  ports:
    - port: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hpa-demo
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 50}

------------------------------------------------------------------------------------
#Ingress
# An Ingress routes HTTP requests to Services by hostname or path. It does nothing without an ingress controller. Many tutorials use ingress-nginx, but it has been retired, so we'll use Traefik.

# 1. Install Helm and Traefik

# bash
# curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
# helm repo add traefik https://traefik.github.io/charts
# helm repo update
#helm install traefik traefik/traefik -n traefik --create-namespace \
# --set service.spec.type=NodePort \
# --set ports.web.nodePort=30090
# kubectl get pods,svc -n traefik

# 2. Save this as ingress.yml

# It sends traffic to your existing nginx-service, so make sure its pods are running.

# yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  ingressClassName: traefik
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
# bash
# kubectl apply -f ingress.yml
# kubectl get ingress
# curl -I http://localhost:30090      # expect 200 OK

# 3. Use it through your ALB

# Create a target group on HTTP port 30090 and register the node.
# On the node's security group, allow TCP 30090 from the ALB's security group.
# Point the ALB's HTTP:80 listener to this new target group.

# The path is now ALB → Traefik (30090) → Ingress rule → nginx-service → pod.
