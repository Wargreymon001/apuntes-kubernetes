# CKA -- Upgrade de Release con Valores Personalizados (Helm)

## 🎯 Objetivo de este paso

Modificar un release existente usando:

-   Archivo de valores personalizados (`--values`)
-   Overrides por línea de comando (`--set`)
-   Verificación del estado
-   Revisión del historial
-   Validación de cambios en el cluster

Este paso evalúa conocimientos reales de Helm en escenarios de
actualización.

------------------------------------------------------------------------

## 1️⃣ Ver archivo de valores personalizados

``` bash
cat /root/nginx-values.yaml
```

Este archivo puede contener:

-   Incremento de replicas
-   Límites y requests de recursos
-   Annotations personalizadas

Helm no guarda automáticamente tu values.yaml original, por lo que cada
upgrade puede modificar la configuración previa.

------------------------------------------------------------------------

## 2️⃣ Ejecutar Upgrade usando archivo values

``` bash
helm upgrade my-nginx-ingress nginx-stable/nginx-ingress   --namespace nginx-ingress   --values /root/nginx-values.yaml
```

### Desglose

-   `helm upgrade` → modifica un release existente
-   `my-nginx-ingress` → nombre del release
-   `nginx-stable/nginx-ingress` → chart
-   `--values` → archivo YAML con configuración personalizada

------------------------------------------------------------------------

## 3️⃣ Upgrade adicional usando --set

Ejemplo:

``` bash
helm upgrade my-nginx-ingress nginx-stable/nginx-ingress   --namespace nginx-ingress   --values /root/nginx-values.yaml   --set controller.service.annotations."service\.kubernetes\.io/load-balancer-source-ranges"=0.0.0.0/0
```

### Nota importante

Si una clave contiene puntos (`.`), deben escaparse con `\.`\
De lo contrario, Helm interpretará los puntos como estructura jerárquica
YAML.

------------------------------------------------------------------------

## 4️⃣ Verificar estado del release

``` bash
helm status my-nginx-ingress -n nginx-ingress
```

------------------------------------------------------------------------

## 5️⃣ Ver historial del release

``` bash
helm history my-nginx-ingress -n nginx-ingress
```

Cada upgrade crea una nueva revisión.

Ejemplo:

REVISION STATUS CHART\
1 deployed\
2 deployed\
3 deployed

------------------------------------------------------------------------

## 6️⃣ Verificar que las réplicas cambiaron

``` bash
kubectl get pods -n nginx-ingress
```

Si replicaCount aumentó, habrá más pods en estado Running.

------------------------------------------------------------------------

## 7️⃣ Verificar recursos aplicados

``` bash
kubectl describe deployment -n nginx-ingress
```

Buscar secciones:

-   Limits
-   Requests

------------------------------------------------------------------------

## 🔥 Rollback (si algo falla)

``` bash
helm rollback my-nginx-ingress 1 -n nginx-ingress
```

Esto vuelve a la revisión anterior.

------------------------------------------------------------------------

## 🧠 Conceptos Clave

Install → crea release\
Upgrade → modifica release\
History → muestra revisiones\
Rollback → revierte cambios

------------------------------------------------------------------------

## ⚠️ Errores Comunes

❌ Olvidar `--namespace`\
❌ Escribir mal el nombre del release\
❌ No revisar `helm history`\
❌ No verificar pods después del upgrade\
❌ No escapar claves con puntos en `--set`

------------------------------------------------------------------------

## 📌 Resumen

El comando `helm upgrade` permite modificar un release existente sin
eliminarlo.

Cada actualización genera una nueva revisión que puede revertirse con
`helm rollback`.
