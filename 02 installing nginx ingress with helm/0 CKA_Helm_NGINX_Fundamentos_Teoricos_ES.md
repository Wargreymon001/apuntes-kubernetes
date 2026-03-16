# Helm & NGINX Ingress -- Fundamentos Teóricos (Preparación CKA)

## 1️⃣ El problema que Helm resuelve

Instalar aplicaciones complejas manualmente en Kubernetes requiere
múltiples archivos YAML:

-   Namespace
-   Deployment
-   Service
-   ConfigMap
-   Roles / ClusterRoles
-   ServiceAccounts
-   Webhooks
-   IngressClass
-   Y más...

Gestionar y actualizar todos estos recursos manualmente es propenso a
errores y consume mucho tiempo.

Helm simplifica este proceso.

------------------------------------------------------------------------

## 2️⃣ ¿Qué es Helm?

Helm es el gestor de paquetes de Kubernetes.

Comparable a:

-   apt (Linux)
-   npm (Node.js)
-   pip (Python)

Con Helm puedes instalar aplicaciones complejas en Kubernetes con un
solo comando:

``` bash
helm install my-release chart-name
```

------------------------------------------------------------------------

## 3️⃣ Conceptos Clave

### 🔹 Chart

Un Chart es un paquete de aplicación para Kubernetes.

Contiene:

-   Templates YAML
-   Archivo values.yaml (configuración)
-   Metadatos

Es básicamente un paquete desplegable.

------------------------------------------------------------------------

### 🔹 Repository

Un repositorio Helm almacena charts.

Ejemplo:

``` bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

------------------------------------------------------------------------

### 🔹 Release (MUY IMPORTANTE)

Un Release es una instancia instalada de un Chart.

Ejemplo:

``` bash
helm install my-nginx ingress-nginx/ingress-nginx
```

`my-nginx` es el nombre del release.

Puedes instalar el mismo chart varias veces con diferentes nombres.

------------------------------------------------------------------------

### 🔹 values.yaml

Contiene parámetros configurables del chart.

Ejemplo:

``` yaml
service:
  type: NodePort
```

Si no se proporcionan valores personalizados, se usan los valores por
defecto.

------------------------------------------------------------------------

## 4️⃣ Cómo funciona Helm internamente

Helm utiliza:

Templates + Values = YAML final renderizado

Ejemplo:

Template:

``` yaml
replicas: {{ .Values.replicaCount }}
```

values.yaml:

``` yaml
replicaCount: 3
```

Resultado final:

``` yaml
replicas: 3
```

Helm genera los manifiestos finales y los aplica al cluster.

------------------------------------------------------------------------

## 5️⃣ Comandos fundamentales de Helm

### Añadir repositorio

``` bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

### Actualizar repositorios

``` bash
helm repo update
```

### Buscar charts

``` bash
helm search repo ingress-nginx
```

### Instalar un chart

``` bash
helm install my-ingress ingress-nginx/ingress-nginx
```

### Ver releases instalados

``` bash
helm list
```

### Ver estado de un release

``` bash
helm status my-ingress
```

### Actualizar configuración

``` bash
helm upgrade my-ingress ingress-nginx/ingress-nginx --set service.type=NodePort
```

### Rollback

``` bash
helm rollback my-ingress 1
```

### Desinstalar

``` bash
helm uninstall my-ingress
```

------------------------------------------------------------------------

## 6️⃣ ¿Qué es NGINX Ingress?

Un Ingress Controller que:

-   Expone servicios HTTP/HTTPS
-   Hace routing basado en host/path
-   Maneja TLS

Sin un Ingress Controller, un recurso Ingress no hace nada.

NGINX Ingress es una de las implementaciones más usadas.

------------------------------------------------------------------------

## 7️⃣ Qué suele evaluar la CKA

-   Añadir repos Helm
-   Instalar aplicaciones con Helm
-   Modificar valores
-   Hacer upgrade
-   Hacer rollback
-   Troubleshooting de instalaciones Helm

------------------------------------------------------------------------

## 8️⃣ Diferencia importante

Helm instala y gestiona releases.

kubectl inspecciona y depura recursos del cluster.

Ambos son necesarios en el examen.

------------------------------------------------------------------------

## 9️⃣ Errores comunes de principiantes

❌ Confundir chart con release\
❌ Olvidar el namespace\
❌ No actualizar el repo\
❌ No revisar los pods después de instalar\
❌ No entender values.yaml

------------------------------------------------------------------------

## 🔥 Resumen rápido

Helm = Gestor de paquetes Kubernetes\
Chart = Paquete de aplicación\
Release = Instancia instalada\
Repositorio = Almacén de charts\
values.yaml = Configuración\
Templates = YAML dinámico
