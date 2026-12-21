# k8s-monstruo

Laboratorio personal: un clúster de Kubernetes local que crece fase a fase, gestionado con GitOps.
Sirve de base para practicar operación de Elasticsearch con ECK y otros operadores.

**Fase 0 (base):** clúster kind multizona, Istio con Gateway API como punto de entrada y Argo CD
con el patrón app-of-apps.

## Arquitectura

| Pieza | Qué hace | Versión |
|---|---|---|
| kind | 1 control-plane + 3 workers, cada worker en una zona (`zona-a`, `zona-b`, `zona-c`) | v1.7.0 |
| Istio | Implementa Gateway API. El tráfico entra por un `Gateway` y se reparte con `HTTPRoute` | 1.32.2 |
| Argo CD | Despliega desde este repositorio todo lo que hay en `apps/` | 3.6.6 |
| Operador ECK | Primera aplicación gestionada por GitOps | chart 3.6.0 |

Argo CD es accesible en `http://argocd.localhost`, sin `port-forward`.

## Estructura del repositorio

```
.
├── kind-monstruo.yaml        # Clúster: nodos, zonas y mapeo de puertos
├── istio-configmap.yaml      # Personaliza el Service del gateway (NodePort 30080)
├── istio-gateway.yaml        # Gateway de Gateway API (escucha *.localhost:80)
├── argocd-values.yaml        # Valores de Helm de Argo CD (server.insecure)
├── argocd-route.yaml         # HTTPRoute argocd.localhost -> argocd-server
├── bootstrap/
│   └── root-app.yaml         # Aplicación raíz: se aplica una vez a mano
└── apps/
    └── eck-operator.yaml     # Operador ECK desde el repositorio Helm de Elastic
```

## Cómo viaja una petición hasta Argo CD

1. El nombre `argocd.localhost` se resuelve a `127.0.0.1`: `*.localhost` siempre apunta a la propia
   máquina, sin preguntar a ningún DNS.
2. El navegador se conecta a `127.0.0.1:80`. Ahí escucha Docker gracias a `extraPortMappings`, solo
   en loopback (`listenAddress: 127.0.0.1`), así que no queda expuesto a la red local.
3. Docker reenvía la conexión al contenedor del control-plane, puerto `30080`.
4. kube-proxy tiene una regla para el NodePort `30080` y manda el tráfico a un pod del gateway, esté
   en el nodo que esté.
5. Ese pod es un Envoy configurado por `istiod` a partir del recurso `Gateway`.
6. Envoy lee la cabecera `Host` y la compara con el listener `*.localhost` y con el `HTTPRoute`.
7. El `HTTPRoute` apunta al Service `argocd-server:80`, y Envoy envía directamente a la IP del pod.
8. El pod `argocd-server` responde en HTTP gracias a `server.insecure`.

## Reconstruir el clúster desde cero

Pasos manuales (bootstrap):

```bash
kind create cluster --config kind-monstruo.yaml

# CRDs de Gateway API + Istio (perfil minimal), según la guía de Istio con Gateway API
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/<VERSION>/standard-install.yaml
istioctl install --set profile=minimal -y

kubectl create namespace istio-ingress
kubectl apply -f istio-configmap.yaml     # el ConfigMap antes que el Gateway
kubectl apply -f istio-gateway.yaml

helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace -f argocd-values.yaml
kubectl apply -f argocd-route.yaml

kubectl apply -f bootstrap/root-app.yaml
```

Automático (Argo CD desde `apps/`):

- Operador ECK

Pendiente: meter Istio, el Gateway, la ruta y el propio Argo CD en `apps/` para reducir el bootstrap
a dos o tres comandos.

## Lo que he aprendido

**Los recursos que crea un controlador no se editan a mano.** El Service del gateway lo crea Istio:
si lo cambio directamente, Istio lo devuelve a su estado en la siguiente reconciliación. Lo correcto
es cambiar lo que le pido al controlador, en este caso con `infrastructure.parametersRef` apuntando
a un ConfigMap. Es el mismo patrón que con ECK y sus Services.

**El 307 de Argo CD.** Argo CD redirigía todo a HTTPS porque no tenía `server.insecure`, y el puerto
443 no está mapeado. Lo añadí en `argocd-values.yaml`. Ese ajuste vive en un ConfigMap que Argo CD
solo lee al arrancar, así que después de cambiarlo hay que reiniciar el pod. Es un fallo típico al
poner Argo CD detrás de un Ingress o un Gateway.

**`selfHeal` no es lo mismo que `prune`.** `selfHeal` revierte los cambios hechos a mano en el
clúster. `prune` borra lo que desaparece de git: si borro `apps/eck-operator.yaml`, la aplicación
raíz borra la Application `eck-operator`. Pero sin el finalizer
`resources-finalizer.argocd.argoproj.io`, los recursos del operador se quedan en el clúster,
huérfanos. Con el finalizer se borran en cascada.

**Ingress NGINX está retirado.** Por eso usé Gateway API. Antes de elegir una herramienta, compruebo
que sigue mantenida.

**Argo CD no crea releases de Helm.** El operador ECK no aparece en `helm list`: Argo CD renderiza el
chart y gestiona él mismo los recursos.

**Las CRDs de ECK necesitan `ServerSideApply=true`.** Con el modo por defecto, la anotación
`last-applied-configuration` supera el tamaño máximo.
