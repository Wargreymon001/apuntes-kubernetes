# CKA Hardcore Lab -- Helm Release Failure Recovery (Resolución)

## 📝 Contexto

-   Release: `edge-nginx`
-   Namespace: `ingress-prod`
-   Después de un upgrade:
    -   Pods no están en estado Running
    -   Servicio inaccesible
    -   La versión anterior funcionaba correctamente
-   No se permite reinstalar el chart

Objetivo: Investigar y restaurar la aplicación a un estado funcional.

------------------------------------------------------------------------

## 1️⃣ Verificar existencia y estado del release

``` bash
helm list -n ingress-prod
```

Confirmar que `edge-nginx` aparece en la lista.

``` bash
helm status edge-nginx -n ingress-prod
```

Revisar: - Estado general - Última revisión - Recursos asociados

------------------------------------------------------------------------

## 2️⃣ Inspeccionar estado de los Pods

``` bash
kubectl get pods -n ingress-prod
```

Posibles estados observados:

-   ErrImagePull
-   ImagePullBackOff
-   CrashLoopBackOff

Para más detalle:

``` bash
kubectl describe pod <pod-name> -n ingress-prod
```

Buscar errores como:

-   Failed to pull image
-   Invalid image tag
-   Resource limit issues

------------------------------------------------------------------------

## 3️⃣ Revisar historial del release

``` bash
helm history edge-nginx -n ingress-prod
```

Ejemplo:

REVISION STATUS\
1 deployed\
2 deployed\
3 deployed\
4 deployed

La última revisión suele ser la que introdujo el fallo.

------------------------------------------------------------------------

## 4️⃣ Realizar rollback a la última versión estable

Suponiendo que la revisión 3 era funcional:

``` bash
helm rollback edge-nginx 3 -n ingress-prod
```

Esto:

-   Restaura la configuración anterior
-   Genera automáticamente una nueva revisión
-   No elimina el release

------------------------------------------------------------------------

## 5️⃣ Verificar recuperación

``` bash
helm status edge-nginx -n ingress-prod
kubectl get pods -n ingress-prod
```

Los pods deben volver a estado:

Running

------------------------------------------------------------------------

## 6️⃣ Confirmar número de réplicas

``` bash
kubectl get deployment -n ingress-prod
```

O más detallado:

``` bash
kubectl describe deployment <deployment-name> -n ingress-prod
```

Buscar sección:

Replicas:

------------------------------------------------------------------------

## 🎯 Diagnóstico Técnico (Modo Entrevista)

El último upgrade introdujo una configuración inválida (por ejemplo, un
tag de imagen incorrecto), lo que provocó que los pods fallaran al
iniciar.

Se revisó el historial del release con `helm history`, se identificó la
última revisión estable y se ejecutó un `helm rollback` para restaurar
la aplicación.

Posteriormente se verificó que los pods estuvieran en estado Running y
que el número de réplicas fuera el esperado.

------------------------------------------------------------------------

## 🧠 Conceptos Evaluados

-   Uso correcto de `helm status`
-   Diagnóstico de pods con `kubectl`
-   Interpretación de `helm history`
-   Uso de `helm rollback`
-   Verificación posterior a la recuperación

------------------------------------------------------------------------

## 📌 Resumen

Ante un fallo tras un `helm upgrade`:

1.  Revisar estado del release
2.  Analizar pods
3.  Consultar historial
4.  Ejecutar rollback
5.  Verificar recuperación

No reinstalar el chart si no es necesario.
