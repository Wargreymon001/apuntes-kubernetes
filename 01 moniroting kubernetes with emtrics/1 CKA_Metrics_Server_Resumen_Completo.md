# CKA -- Monitoring Kubernetes with Metrics Server (Resumen Completo)

## 1️⃣ ¿Qué es Metrics Server?

Metrics Server es un componente del cluster que:

-   Recoge métricas de CPU y memoria de nodos y pods.
-   Expone esas métricas a través de la Metrics API.
-   Permite el uso de:
    -   `kubectl top`
    -   HPA (Horizontal Pod Autoscaler)

⚠️ Sin Metrics Server, `kubectl top` NO funciona.

------------------------------------------------------------------------

## 2️⃣ ¿Qué mide?

Métricas disponibles: - CPU usage - Memory usage

NO mide: - Disco - Network - Latencia - Métricas avanzadas (eso sería
Prometheus)

------------------------------------------------------------------------

## 3️⃣ Arquitectura simplificada

Kubelet → Metrics Server → Metrics API → kubectl top

1.  Kubelet recoge métricas del nodo.
2.  Metrics Server las agrega.
3.  Se exponen vía Metrics API.
4.  `kubectl top` las consulta.

------------------------------------------------------------------------

## 4️⃣ Comandos fundamentales

### Ver nodos

``` bash
kubectl get nodes
k get nodes
```

Salida típica:

    NAME            STATUS   ROLES           AGE   VERSION
    controlplane    Ready    control-plane   26d   v1.35.0
    node01          Ready    <none>          26d   v1.35.0

------------------------------------------------------------------------

### Ver métricas de todos los nodos

``` bash
kubectl top nodes
k top nodes
```

------------------------------------------------------------------------

### Ver métricas de un nodo específico

``` bash
kubectl top node node01
k top no node01
```

------------------------------------------------------------------------

### Ver métricas de pods

``` bash
kubectl top pods
kubectl top pods -A
```

------------------------------------------------------------------------

## 5️⃣ Interpretación de la salida

Ejemplo:

    NAME     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
    node01   36m          3%     561Mi           31%

### CPU

-   1000m = 1 CPU
-   36m = 0.036 CPU
-   3% = uso bajo

### Memoria

-   561Mi = 561 Mebibytes
-   31% = uso moderado

Conclusión: Nodo saludable.

------------------------------------------------------------------------

## 6️⃣ Cómo razonar en el examen

Preguntas clave:

-   ¿CPU \> 80%? → Posible saturación
-   ¿Memoria \> 80%? → Riesgo OOM
-   ¿Nodo NotReady? → Problema crítico

------------------------------------------------------------------------

## 7️⃣ Error típico

    error: Metrics API not available

Solución:

``` bash
k get pods -n kube-system
```

Verificar que `metrics-server` esté en Running.

------------------------------------------------------------------------

## 8️⃣ Diferencia controlplane vs worker

### Control Plane

-   API Server
-   Scheduler
-   Controller Manager
-   etcd

### Worker

-   Ejecuta pods

------------------------------------------------------------------------

## 9️⃣ Lo que realmente evalúa este ejercicio

-   Uso correcto de `kubectl top`
-   Interpretación de millicores
-   Diagnóstico rápido de recursos
-   Diferenciar nodos

------------------------------------------------------------------------

## 🔟 Comandos que debes memorizar

``` bash
k get nodes
k top nodes
k top node <nombre>
k top pods -A
k get pods -n kube-system
```

------------------------------------------------------------------------

## 🎯 Resumen final

-   Metrics Server habilita `kubectl top`

-   1000m = 1 CPU

-   Mi = Mebibytes

-   80% = alerta

-   Nodo Ready = saludable
