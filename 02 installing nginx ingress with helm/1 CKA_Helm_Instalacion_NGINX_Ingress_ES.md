# CKA -- Instalación de NGINX Ingress con Helm (Paso de Configuración)

## 🎯 Objetivo de este paso

Instalar el chart `nginx-ingress` utilizando Helm con configuraciones
personalizadas mediante el uso de `--set`.

Este paso es importante porque evalúa:

-   Uso correcto de Helm
-   Modificación de valores del chart
-   Trabajo con namespaces
-   Verificación de instalación

------------------------------------------------------------------------

## 1️⃣ Crear el Namespace

Antes de instalar el chart, debemos crear el namespace:

``` bash
kubectl create namespace nginx-ingress
```

Helm no crea el namespace automáticamente (salvo que se use
`--create-namespace`).

Si el namespace no existe, la instalación fallará.

------------------------------------------------------------------------

## 2️⃣ Comando de Instalación Explicado

``` bash
helm install my-nginx-ingress nginx-stable/nginx-ingress   --namespace nginx-ingress   --set controller.replicaCount=2   --set controller.service.type=NodePort   --set controller.service.httpPort.nodePort=30080   --set controller.service.httpsPort.nodePort=30443
```

------------------------------------------------------------------------

## 🔍 Desglose del Comando

### 🔹 helm install my-nginx-ingress

-   `my-nginx-ingress` es el nombre del release.
-   Es fundamental para:
    -   `helm status`
    -   `helm upgrade`
    -   `helm rollback`
    -   `helm uninstall`

------------------------------------------------------------------------

### 🔹 nginx-stable/nginx-ingress

-   `nginx-stable` → repositorio
-   `nginx-ingress` → chart

------------------------------------------------------------------------

### 🔹 --namespace nginx-ingress

Indica el namespace donde se instalará el release.

------------------------------------------------------------------------

### 🔹 --set controller.replicaCount=2

Configura el número de réplicas del controller a 2.

Esto crea dos pods del Ingress Controller.

------------------------------------------------------------------------

### 🔹 --set controller.service.type=NodePort

Cambia el tipo de servicio a NodePort.

Se usa normalmente en entornos sin LoadBalancer real.

------------------------------------------------------------------------

### 🔹 --set controller.service.httpPort.nodePort=30080

Define el NodePort HTTP en 30080.

------------------------------------------------------------------------

### 🔹 --set controller.service.httpsPort.nodePort=30443

Define el NodePort HTTPS en 30443.

------------------------------------------------------------------------

## 3️⃣ Verificaciones Posteriores

### 🔹 Ver estado del release

``` bash
helm status my-nginx-ingress -n nginx-ingress
```

------------------------------------------------------------------------

### 🔹 Listar releases

``` bash
helm list -A
```

------------------------------------------------------------------------

### 🔹 Verificar pods

``` bash
kubectl get pods -n nginx-ingress
```

Los pods deben estar en estado Running.

------------------------------------------------------------------------

### 🔹 Verificar servicio

``` bash
kubectl get svc -n nginx-ingress
```

Debe mostrar el tipo NodePort y los puertos 30080 y 30443.

------------------------------------------------------------------------

## 4️⃣ Concepto Clave

Los valores modificados con `--set` provienen del archivo `values.yaml`
del chart.

Puedes inspeccionarlos con:

``` bash
helm show values nginx-stable/nginx-ingress
```

Helm toma esos valores y genera los manifiestos finales dinámicamente.

------------------------------------------------------------------------

## ⚠️ Errores Comunes

❌ No crear el namespace\
❌ Escribir mal la ruta del value en `--set`\
❌ No verificar los pods después de instalar\
❌ No usar el namespace correcto en `helm status`

------------------------------------------------------------------------

## 🧠 Resumen Rápido

-   Crear namespace antes de instalar\
-   Usar `helm install` con `--set` para modificar valores\
-   Verificar con `helm status`\
-   Confirmar pods y servicios con `kubectl`
