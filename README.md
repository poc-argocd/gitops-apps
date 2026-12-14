# gitops-apps

Manifiestos Kustomize de las aplicaciones. Los ambientes son carpetas (`overlays/<env>`), nunca ramas.
El CI de cada app cambia solo el tag de imagen del overlay mediante un PR del bot.
Dev se fusiona solo; qa/uat (team `qa`) y prod (team `sre`) requieren revisión de code owner.

## Estructura

```
bases/web-service/          plantilla común: Deployment, Service, HPA, PDB (sin réplicas fijas)
components/                 piezas opcionales reutilizables (vacío por ahora)
apps/pagos-api/base/        usa la plantilla: nombre, namespace, puerto 9898, health checks, variables comunes
apps/pagos-api/overlays/<env>/
  kustomization.yaml        images (el CI cambia solo el tag), patches y configMapGenerator (merge)
  config.env                variables del ambiente (mensaje y color de podinfo)
  patch-hpa.yaml            mínimo y máximo de réplicas
  externalsecret.yaml       contraseña de BD vía External Secrets (store "fake" de plataforma)
```

Argo CD descubre cada `apps/*/overlays/*` con un ApplicationSet (git directory generator) definido en `gitops-platform`.
