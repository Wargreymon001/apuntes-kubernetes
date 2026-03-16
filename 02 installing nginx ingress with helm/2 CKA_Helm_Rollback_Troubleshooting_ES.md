# CKA -- Rollback y Troubleshooting con Helm

## 🎯 Objetivo de este paso

Practicar:

-   Provocar un error en un release
-   Detectar el fallo en los pods
-   Revisar el historial del release
-   Realizar un rollback
-   Verificar la recuperación

Este es un escenario muy realista de administración en producción.

------------------------------------------------------------------------

## 1️⃣ Provocar un error (Upgrade inválido)

``` bash
helm upgrade my-nginx-ingress nginx-stable/nginx-ingress   --namespace nginx-ingress   --set controller.image.tag=invalid-tag   --set controller.replicaCount=5
```

### ¿Qué ocurre aquí?

-   Se cambia la imagen del controller a un tag inexistente.
-   Se aumentan las réplicas a 5.

Resultado esperado:

Los pods fallarán al intentar descargar la imagen → `ErrImagePull` o
`ImagePullBackOff`.

------------------------------------------------------------------------

## 2️⃣ Observar el fallo en los Pods

``` bash
kubectl get pods -n nginx-ingress -w
```

Posibles estados:

-   ErrImagePull
-   ImagePullBackOff

Esto confirma que la actualización rompió la aplicación.

------------------------------------------------------------------------

## 3️⃣ Revisar el historial del Release

``` bash
helm history my-nginx-ingress -n nginx-ingress
```

Ejemplo de salida:

REVISION STATUS\
1 deployed\
2 deployed\
3 deployed\
4 deployed

La última revisión es la problemática.

------------------------------------------------------------------------

## 4️⃣ Realizar Rollback

``` bash
helm rollback my-nginx-ingress 3 -n nginx-ingress
```

Esto:

-   Vuelve a la revisión 3
-   Restaura la configuración anterior
-   Genera una nueva revisión automáticamente

------------------------------------------------------------------------

## 5️⃣ Verificar recuperación

``` bash
helm status my-nginx-ingress -n nginx-ingress
kubectl get pods -n nginx-ingress
```

Los pods deben volver a estado:

Running

------------------------------------------------------------------------

## 6️⃣ Ver valores actuales

``` bash
helm get values my-nginx-ingress -n nginx-ingress
```

Muestra la configuración activa después del rollback.

------------------------------------------------------------------------

## 7️⃣ Ver todos los manifiestos generados

``` bash
helm get all my-nginx-ingress -n nginx-ingress
```

Muy útil para troubleshooting detallado.

------------------------------------------------------------------------

## 🧠 Conceptos Clave

-   Cada `helm upgrade` crea una nueva revisión.
-   `helm history` permite ver todas las revisiones.
-   `helm rollback` restaura una revisión anterior.
-   El rollback no elimina el release, solo cambia su configuración.

------------------------------------------------------------------------

## ⚠️ Errores Comunes

❌ No revisar el estado de los pods después del upgrade\
❌ No consultar `helm history` antes del rollback\
❌ Hacer rollback a la revisión incorrecta\
❌ Olvidar especificar el namespace

------------------------------------------------------------------------

## 📌 Resumen

El comando `helm rollback` es esencial para recuperar rápidamente una
aplicación tras una actualización fallida.

Permite volver a un estado estable en segundos sin necesidad de
reinstalar todo el chart.
