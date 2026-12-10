# gitops-apps

Manifiestos Kustomize de las aplicaciones. Los ambientes son carpetas (`overlays/<env>`), nunca ramas.
El CI de cada app cambia solo el tag de imagen del overlay mediante un PR del bot.
Dev se fusiona solo; qa/uat (team `qa`) y prod (team `sre`) requieren revisión de code owner.
