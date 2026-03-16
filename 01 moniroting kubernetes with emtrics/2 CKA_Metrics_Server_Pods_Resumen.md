# CKA -- Monitoring Pods with Metrics Server

## 🎯 Objetivo del Escenario

Mostrar el consumo de CPU y memoria del pod:

pod-hostpath

Que está ejecutándose en el namespace:

default

------------------------------------------------------------------------

## 🧠 Conceptos Clave

### 1️⃣ Metrics Server

-   Permite usar `kubectl top`
-   Recoge métricas de:
    -   Nodes
    -   Pods
-   Sin él → `kubectl top` no funciona

------------------------------------------------------------------------

## 2️⃣ Diferencia con el escenario anterior

  Escenario 1             Escenario 2
  ----------------------- --------------------
  Métricas de Nodes       Métricas de Pods
  Nivel infraestructura   Nivel aplicación
  Recurso cluster-wide    Recurso namespaced

------------------------------------------------------------------------

## 🚀 Paso a Paso en Examen

### 🔹 Paso 1 -- Confirmar que el pod existe

``` bash
k get pods
```

Salida esperada:

    NAME             READY   STATUS    RESTARTS   AGE
    pod-hostpath     1/1     Running   0          32m

------------------------------------------------------------------------

### 🔹 Paso 2 -- Ver métricas del pod

``` bash
k top pod pod-hostpath
```

Salida ejemplo:

    NAME           CPU(cores)   MEMORY(bytes)
    pod-hostpath   0m           2Mi

------------------------------------------------------------------------

## 🧮 Interpretación Técnica

### CPU

-   Se mide en millicores (`m`)
-   1000m = 1 CPU
-   0m = sin uso

Pod en estado idle.

### Memoria

-   2Mi = 2 Mebibytes
-   Consumo extremadamente bajo

Pod completamente saludable.

------------------------------------------------------------------------

## 🔥 Variante Importante

Ver consumo por contenedor:

``` bash
k top pod pod-hostpath --containers
```

Útil si el pod tiene múltiples containers.

------------------------------------------------------------------------

## ⚠️ Errores Típicos en Examen

### ❌ Olvidar confirmar el pod

``` bash
k get pods
```

### ❌ Error: Metrics API not available

``` bash
k get pods -n kube-system
```

Verificar que `metrics-server` esté en Running.

------------------------------------------------------------------------

## 🧠 Flujo Mental Rápido

``` bash
k get pods
k top pod <name>
k top pods
k top pods -A
```

------------------------------------------------------------------------

## 🎯 Qué Evalúa Este Escenario

-   Uso correcto de `kubectl top` en pods
-   Entender que los pods son namespaced
-   Interpretar millicores
-   Diagnóstico básico de recursos

------------------------------------------------------------------------

## 🏁 Resumen Ultra Concentrado

-   Metrics Server → habilita top
-   1000m = 1 CPU
-   Mi = memoria
-   `k top pod <name>` → métricas individuales
-   Pods usan namespace
-   Nodes NO usan namespace
