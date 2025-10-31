# Demo: Entrega continua a Preproducción con GitHub Actions

Este mini-proyecto es una entrega de práctica para la materia *Gestión del Proceso de Desarrollo de Software* (tema: Liberación y despliegue continuo).

Contenido:

- `index.html` — artefacto estático de ejemplo.
- `.github/workflows/deploy-preprod.yml` — workflow que despliega automáticamente a la rama `gh-pages` al hacer push en `main`.

Objetivo:

Simular la entrega continua de artefactos a un entorno de preproducción usando GitHub Actions. La acción publica el contenido en la rama `gh-pages`, que puede exponerse públicamente mediante GitHub Pages (sirve como "servidor" de preproducción para la demo).

Pasos para usar / presentar:

1. Crear un repositorio en GitHub y subir (push) todo el contenido de esta carpeta.
2. Asegurarse de que la rama principal se llame `main` (o ajustar el workflow).
3. Al hacer push a `main` el workflow se activará y publicará el contenido en la rama `gh-pages`.
4. Activar GitHub Pages en la configuración del repo (Settings → Pages) y seleccionar la rama `gh-pages` como fuente, o usar la página automática que Action puede crear.
5. La URL final será `https://<tu-usuario>.github.io/<tu-repo>/` (o similar). Esa URL simula el acceso al entorno de preproducción.

Notas técnicas del workflow:

- El workflow se dispara sobre `push` a `main`.
- Usa `JamesIves/github-pages-deploy-action` para publicar la carpeta raíz (`.`) a la rama `gh-pages`.
- El token usado es el `GITHUB_TOKEN` disponible en Actions; en caso de permisos estrictos podrías crear un Personal Access Token.

Consejos para la demostración (qué mostrar):

- Mostrar el cambio local en `index.html` (por ejemplo, cambiar el texto de versión).
- Hacer commit y push a `main` desde tu equipo.
- Ir a la pestaña Actions en GitHub y mostrar la ejecución del workflow (logs, pasos completados).
- Abrir la URL de GitHub Pages (rama `gh-pages`) y mostrar el cambio cargado — así se simula el entorno de preproducción.

Limitaciones / mejoras posibles:

- Hoy se publica la carpeta raíz; en proyectos reales conviene construir (p. ej. `npm run build`) y publicar `dist/`.
- Para entornos más realistas se puede usar máquinas o servidores reales (SSH/rsync), contenedores Docker y registries, o despliegue sobre Kubernetes con Argo CD/Flux.

Si quieres, puedo:

- Añadir un paso de build (ej. Node + Vite) y publicar sólo `dist/`.
- Proveer un script de demostración para forzar fallos y mostrar rollback.
- Crear un pequeño video/guion para la presentación.
