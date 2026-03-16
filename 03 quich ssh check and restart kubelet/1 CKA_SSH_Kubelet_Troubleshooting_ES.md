# CKA -- SSH y Troubleshooting del kubelet

## Objetivo

Comprender:

-   Por qué es necesario hacer SSH a nodos en la CKA
-   Qué es el kubelet
-   Cómo detectar un nodo NotReady
-   Cómo reiniciar el servicio kubelet
-   Cómo verificar la recuperación

------------------------------------------------------------------------

## 1. ¿Por qué hacer SSH en la CKA?

En entornos reales no todo se soluciona con kubectl.

Algunos problemas están en el nodo:

-   kubelet detenido
-   container runtime fallando
-   CNI roto
-   Disco lleno
-   Certificados inválidos

En el examen pueden pedir:

SSH into node01 and troubleshoot.

------------------------------------------------------------------------

## 2. Componentes importantes en un nodo worker

En cada nodo normalmente existen:

-   kubelet
-   container runtime (containerd)
-   kube-proxy
-   CNI

El kubelet es el componente más crítico.

------------------------------------------------------------------------

## 3. ¿Qué es el kubelet?

El kubelet es el agente que corre en cada nodo y se comunica con el
control plane.

Funciones:

-   Recibe instrucciones del API Server
-   Crea y supervisa Pods
-   Reporta estado del nodo
-   Reporta estado de los contenedores

Si el kubelet se detiene:

-   El nodo pasa a NotReady
-   Los pods pueden marcarse como Unknown
-   El scheduler deja de usar el nodo

------------------------------------------------------------------------

## 4. Detectar problema desde el control plane

``` bash
kubectl get nodes
```

Si aparece:

node01 NotReady

También:

``` bash
kubectl describe node node01
```

------------------------------------------------------------------------

## 5. Acceder por SSH

``` bash
ssh node01
```

------------------------------------------------------------------------

## 6. Verificar estado del kubelet

``` bash
systemctl status kubelet
```

Estados posibles:

-   active (running)
-   inactive (dead)
-   failed
-   restarting

------------------------------------------------------------------------

## 7. Reiniciar kubelet

``` bash
sudo systemctl restart kubelet
```

Verificar nuevamente:

``` bash
systemctl status kubelet
```

------------------------------------------------------------------------

## 8. Revisar logs

``` bash
journalctl -u kubelet -xe
```

------------------------------------------------------------------------

## 9. Verificar recuperación

``` bash
kubectl get nodes
```

Debe pasar de NotReady a Ready.

------------------------------------------------------------------------

## Resumen

El kubelet es el agente principal del nodo.

Si falla:

1.  Detectar nodo NotReady
2.  SSH al nodo
3.  Revisar estado del servicio
4.  Reiniciar si es necesario
5.  Verificar recuperación
