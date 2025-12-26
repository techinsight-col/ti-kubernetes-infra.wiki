## Plataforma de APIs internas en k3s (homelab)

### Objetivo

Establecer una base funcional de Kubernetes usando **k3s en un único nodo local**, con:

* Cluster operativo
* Herramientas básicas instaladas
* Primer microservicio real desplegado
* Separación clara entre **infraestructura** y **código de aplicación**

---

## 1. Preparación del sistema operativo

**Entorno**

* Host: máquina local (single-node)
* OS: Ubuntu Server 24.04
* Kubernetes: k3s

### 1.1 Actualización del sistema

```bash
sudo apt update && sudo apt upgrade -y
sudo reboot
```

### 1.2 Instalación de utilidades básicas

```bash
sudo apt install -y \
  curl \
  wget \
  git \
  ca-certificates \
  gnupg \
  lsb-release \
  htop
```

---

## 2. Instalación de k3s

Se instala k3s con la configuración por defecto (Traefik incluido).

```bash
curl -sfL https://get.k3s.io | sh -
```

### 2.1 Verificación del servicio

```bash
sudo systemctl status k3s
```

---

## 3. Configuración de kubectl (sin sudo)

### 3.1 Copia del kubeconfig

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

### 3.2 Persistencia de la variable de entorno

```bash
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

### 3.3 Validación del cluster

```bash
kubectl get nodes
kubectl get pods -A
```

Resultado esperado:

* Nodo en estado `Ready`
* Pods del namespace `kube-system` ejecutándose correctamente

---

## 4. Instalación de Helm

Helm se utilizará en fases posteriores (PostgreSQL, observabilidad, Argo CD).

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verificación:

```bash
helm version
```

---

## 5. Repositorios utilizados

### 5.1 Infraestructura (GitOps)

Repositorio dedicado a manifests y configuración Kubernetes:

```
https://github.com/techinsight-col/ti-kubernetes-infra
```

Estructura base:

```text
ti-kubernetes-infra/
└── k8s/
    └── base/
        ├── namespaces/
        │   └── internal-platform.yaml
        └── apps/
            └── users-api/
                ├── deployment.yaml
                └── service.yaml
```

---

### 5.2 Aplicación (API)

Repositorio de la primera API desplegada:

```
https://github.com/techinsight-col/ti-clojure-webapi
```

Características:

* Proyecto Clojure
* Gestión de dependencias con `deps.edn`
* Endpoint de salud: `/health`

---

## 6. Containerización de la API Clojure

El proyecto **no utiliza Leiningen**, por lo tanto se ejecuta directamente con **Clojure CLI**.

### 6.1 Dockerfile

Archivo `Dockerfile` en la raíz del repositorio `ti-clojure-webapi`:

```dockerfile
FROM clojure:tools-deps-alpine

WORKDIR /app

COPY deps.edn .
COPY src ./src

EXPOSE 3000

CMD ["clojure", "-M", "-m", "ti-clojure-webapi.core"]
```

> El namespace `ti-clojure-webapi.core` debe contener la función `-main`.

---

### 6.2 Build de la imagen

```bash
docker build -t ti-clojure-webapi:local .
```

### 6.3 Validación local

```bash
docker run -p 3000:3000 ti-clojure-webapi:local
curl http://localhost:3000/health
```

---

## 7. Carga de la imagen en k3s

k3s utiliza containerd, por lo que la imagen se importa manualmente:

```bash
docker save ti-clojure-webapi:local | sudo k3s ctr images import -
```

Verificación:

```bash
sudo k3s ctr images ls | grep ti-clojure
```

---

## 8. Namespace de la plataforma

Archivo:
`k8s/base/namespaces/internal-platform.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: internal-platform
```

Aplicación:

```bash
kubectl apply -f k8s/base/namespaces/internal-platform.yaml
```

---

## 9. Deployment de la API

Archivo:
`k8s/base/apps/users-api/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: users-api
  namespace: internal-platform
spec:
  replicas: 1
  selector:
    matchLabels:
      app: users-api
  template:
    metadata:
      labels:
        app: users-api
    spec:
      containers:
        - name: users-api
          image: ti-clojure-webapi:local
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
```

Aplicación:

```bash
kubectl apply -f k8s/base/apps/users-api/deployment.yaml
```

---

## 10. Service interno

Archivo:
`k8s/base/apps/users-api/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: users-api
  namespace: internal-platform
spec:
  selector:
    app: users-api
  ports:
    - port: 80
      targetPort: 3000
```

Aplicación:

```bash
kubectl apply -f k8s/base/apps/users-api/service.yaml
```

---

## 11. Prueba de conectividad interna

```bash
kubectl run --rm -it \
  --image=curlimages/curl \
  --restart=Never \
  --generate-name=curl- \
  -n internal-platform \
  -- curl http://users-api/health
```

Resultado esperado:

* Respuesta `200 OK`

---

## 12. Resultado final de la Semana 1

* Cluster k3s funcional
* Helm instalado
* Namespace dedicado
* API real desplegada
* Probes configuradas
* Separación clara entre infraestructura y aplicación

---

## Próximo paso

**Semana 2 – Microservicios**

* ConfigMaps por entorno
* Segundo microservicio (`orders-api`)
* Inicio de autenticación (JWT)
