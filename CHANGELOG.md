# Historial de cambios

Todos los cambios relevantes del proyecto **MultiMateriales Los Alpes** se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/) (`MAYOR.MENOR.PARCHE`):

- **MAYOR:** cambios incompatibles.
- **MENOR:** funcionalidades nuevas compatibles.
- **PARCHE:** correcciones.

Cada versión está etiquetada en GitHub (`v1.0.0`, `v1.1.0`, `v1.2.0`) y tiene su *Release*.

## [Sin publicar]

### Documentación
- `docs/SOLUCION-PROBLEMAS.md`: el problema 10 registra que el token de Docker Hub expuesto se revocó y se reemplazó en CircleCI el 7 de diciembre de 2026.

## [1.2.0] - 2026-12-07 — Entrega final (Escenario 7)

### Agregado
- **CircleCI** como segundo servicio de integración continua en la nube, en reemplazo de Codeship (`.circleci/config.yml`). En cada push o pull request:
  - Ejecuta las pruebas unitarias.
  - Construye las imágenes y levanta el `docker compose`.
  - Verifica la comunicación `app ↔ db` por nombre de servicio.
  - Corre las pruebas de integración.
- **Publicación de imágenes en Docker Hub** desde CircleCI (rama `main`, etiquetas de versión y de commit). Las credenciales son variables secretas del proyecto en CircleCI.
- **Workflow de versiones** en GitHub Actions (`.github/workflows/release.yml`). Al subir una etiqueta `vX.Y.Z`:
  - Publica las imágenes en GitHub Container Registry (`ghcr.io`).
  - Crea la *GitHub Release* con las notas de este archivo.
- `CHANGELOG.md` con el historial de las tres entregas y etiquetas de versión semántica.
- Versión de la aplicación visible en la API (`/api/health`, `/api/info`) y en la interfaz.
- Insignias (*badges*) de GitHub Actions, CircleCI y versión en el `README.md`.

### Cambiado
- Versión de la aplicación e imágenes locales: `1.2.0` — `926f0b4`.
- `README.md`: sección de integración continua con los tres servicios y las versiones — `5cabe2e`.

### Corregido
- Las pruebas se agrupan en suites (`describe`). Así el reporte JUnit incluye `<testsuite>` y CircleCI lo acepta; antes fallaba con *"invalid testsuites element: testcase"* — `a82f099`.

### Demostración de integración continua
- Build fallido intencional por un error en el costo promedio ponderado (la prueba unitaria esperaba `32950` y obtuvo `34000`) y su corrección. Se ejecutó a la vez en Jenkins (#6 ✗ / #7 ✓), GitHub Actions y CircleCI — `01f8769` / `3fde78c`.

## [1.1.0] - 2026-11-23 — Entrega 2 (Escenario 5): Jenkins

### Agregado
- Imagen propia de la base de datos `multimateriales-db` (PostgreSQL 16.6 con el esquema inicial) — `1f3aec4`.
- Script `scripts/verificar-comunicacion.sh` que comprueba la comunicación `app ↔ db` por nombre de servicio, con un dato de ida y vuelta — `2502924`.
- Jenkins en contenedor (`jenkins/jenkins:2.580.2-lts-jdk21`) con volumen `jenkins_home` — `024406e`:
  - Plugins declarados en `plugins.txt`.
  - Configuración como código (JCasC): usuario, credencial y job.
- `Jenkinsfile` con las etapas **Checkout → Build → Test**, bloque `post` y disparo automático **Poll SCM** cada 2 minutos — `47469c1`.
- Guía de implementación de Jenkins (`docs/JENKINS.md`) — `4f8af97`.

### Cambiado
- Etiqueta de las imágenes configurable con `IMAGE_TAG`, para aislar los builds de CI de los de desarrollo — `95f3eec`.

### Corregido (observaciones del docente sobre la Entrega 1)
- Dockerfile: todas las etapas parten de la imagen oficial `node:22.12.0-alpine3.21` con huella `sha256`; ya no hay `FROM base` — `670aacc`.
- `docker-compose.yml` ya no contiene contraseñas: las credenciales se cargan con `env_file: .env`. Adminer quedó fijado por versión y huella — `a60fc36`.

### Demostración de integración continua
- Build fallido intencional (`DB_HOST=localhost`) y su corrección (`DB_HOST=db`): `053da97` / `ecc3f7d` y `2dcce07` / `3f9867b`.

## [1.0.0] - 2026-11-09 — Entrega 1 (Escenario 3): contenedores

### Agregado
- Interfaz web de inventario — `367eb2f`:
  - Productos con imagen, marca y vencimiento.
  - Entradas, salidas y ajustes.
  - Remisiones imprimibles y panel de indicadores.
- API REST con Node.js + Express y persistencia en PostgreSQL. Transacciones con bloqueo de filas y costo promedio ponderado — `02b0eea`.
- Pruebas unitarias de las reglas de negocio y pruebas de integración API ↔ PostgreSQL — `5ae1d65`.
- `Dockerfile` multietapa (dependencias, pruebas y ejecución) con imagen oficial de Node.js y `.dockerignore` — `ce41b31`.
- `docker-compose.yml` con los servicios `app`, `db` y `adminer`, red propia `backend`, volumen `db_data` y `.env.example` — `8176c97`.
- GitHub Actions: construye las imágenes y prueba la comunicación en cada push y pull request — `3df92f3`.
- README con guía de Docker para principiantes — `28956cb`.

### Cambiado
- `actions/checkout` actualizado a v5 (Node.js 24) para eliminar la advertencia de obsolescencia — `fca2d26`.

[Sin publicar]: https://github.com/sposadam/multimateriales-los-alpes/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/sposadam/multimateriales-los-alpes/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/sposadam/multimateriales-los-alpes/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/sposadam/multimateriales-los-alpes/releases/tag/v1.0.0
