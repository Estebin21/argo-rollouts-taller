# Taller Argo Rollouts - Entrega progresiva en Kubernetes

Esteban Narvaez - ISWZ3205 Procesos de Software - UDLA

## Estructura

- `k8s/`: estrategia Canary (pasos de 20%, pausa manual y pausas de 60 s). Rollout `rollouts-demo` y su Service.
- `k8s-bluegreen/`: estrategia Blue Green con promocion manual. Rollout `rollouts-demo-bg` y los Services active y preview.

## Imagenes

- v1: `argoproj/rollouts-demo:blue`
- v2: `argoproj/rollouts-demo:yellow`
- v3 defectuosa (rollback): `argoproj/rollouts-demo:bad-red`

## Uso

    kubectl create namespace demo-rollouts
    kubectl apply -n demo-rollouts -f k8s
    kubectl create namespace demo-bluegreen
    kubectl apply -n demo-bluegreen -f k8s-bluegreen
