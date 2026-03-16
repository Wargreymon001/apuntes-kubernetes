# CKA -- Monitoring Kubernetes with Metrics Server (Sorting Metrics)

## 🎯 Objetivo del Escenario

Mostrar las métricas del pod `php-apache` y ordenar el uso de los
contenedores dentro del pod por memoria.

------------------------------------------------------------------------

## 🧠 Conceptos Clave

-   `kubectl top` permite ver métricas de CPU y memoria.
-   `--containers` muestra métricas por contenedor dentro del pod.
-   `--sort-by` permite ordenar por:
    -   `cpu`
    -   `memory`

------------------------------------------------------------------------

## 🚀 Comando Correcto

``` bash
kubectl top pod php-apache --containers --sort-by=memory
```

------------------------------------------------------------------------

## 🔍 Desglose del Comando

  Parte                Función
  -------------------- ---------------------------------
  `kubectl top`        Muestra métricas
  `pod php-apache`     Especifica el pod
  `--containers`       Muestra métricas por contenedor
  `--sort-by=memory`   Ordena por consumo de memoria

------------------------------------------------------------------------

## 📊 Ejemplo de Salida

    POD          NAME         CPU(cores)   MEMORY(bytes)
    php-apache   container2   5m           30Mi
    php-apache   container1   2m           10Mi

El contenedor que más memoria consume aparece primero.

------------------------------------------------------------------------

## 🧪 Ejemplo Real Observado

``` bash
kubectl top pod emptydir-simple --containers --sort-by=memory
```

Salida:

    POD               NAME         CPU(cores)   MEMORY(bytes)
    emptydir-simple   container1   0m           0Mi
    emptydir-simple   container2   0m           0Mi

Interpretación: - Ambos contenedores consumen 0m CPU y 0Mi memoria. - El
orden no cambia porque el consumo es idéntico.

------------------------------------------------------------------------

## ⚠️ Errores Típicos en Examen

❌ Usar `| sort` en lugar de `--sort-by`\
❌ Olvidar `--containers`\
❌ Intentar ordenar manualmente

------------------------------------------------------------------------

## 🧠 Mini Chuleta

``` bash
k top pods --sort-by=cpu
k top pods --sort-by=memory
k top pod <name> --containers
k top pod <name> --containers --sort-by=memory
```

------------------------------------------------------------------------

## 🎯 Qué Evalúa Este Escenario

-   Uso correcto de flags en `kubectl top`
-   Comprensión de métricas por contenedor
-   Capacidad de ordenar métricas
-   Interpretación correcta de resultados
