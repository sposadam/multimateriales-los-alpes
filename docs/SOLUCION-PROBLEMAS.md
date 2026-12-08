# Sugerencias para la solución de problemas

Problemas que **ocurrieron de verdad** durante las tres entregas del proyecto. Cada uno incluye la causa, la solución, cómo prevenirlo y la evidencia en el repositorio o en los servicios de CI.

| # | Problema | Dónde |
|---|---|---|
| 1 | La imagen base no tenía versión fija | Docker / Jenkins |
| 2 | Había contraseñas en `docker-compose.yml` | Docker Compose |
| 3 | El motor Docker estaba apagado (`failed to connect to the docker API`) | Docker Desktop / Jenkins |
| 4 | Al cambiar la contraseña con el volumen existente, la base no aceptaba la nueva | PostgreSQL |
| 5 | El equipo se suspendió en medio de un build de Jenkins | Jenkins local |
| 6 | CircleCI rechazó el reporte JUnit | CircleCI |
| 7 | GitHub Actions advertía que Node.js 20 está obsoleto en `actions/checkout@v4` | GitHub Actions |
| 8 | Git Bash convertía las rutas y rompía URLs y volúmenes | Windows / Git Bash |
| 9 | El primer pipeline de CircleCI no publicó las imágenes | CircleCI / Docker Hub |
| 10 | Un token de Docker Hub quedó expuesto | Seguridad |

---

### 1. La imagen base no tenía versión fija
- **Síntoma:** observación del docente en la Entrega 1: *"usa una imagen base sin versión fija (o latest)"*.
- **Causa:** el `Dockerfile` tenía etapas `FROM base AS test` / `FROM base AS runtime`, que se leen como imágenes sin versión. Además, Jenkins usaba la etiqueta móvil `jenkins/jenkins:lts-jdk21`.
- **Solución:** cada `FROM` usa la imagen oficial con versión y huella:
  - `node:22.12.0-alpine3.21@sha256:…`
  - `postgres:16.6-alpine3.21@sha256:…`
  - `jenkins/jenkins:2.580.2-lts-jdk21@sha256:…`
- **Prevención:** revisión con `git grep -nE "^FROM|image:"` antes de cada entrega; nunca `latest` ni etiquetas móviles.
- **Evidencia:** commits `670aacc` y `024406e`.

### 2. Había contraseñas en `docker-compose.yml`
- **Síntoma:** observación del docente en la Entrega 1: *"hay contraseñas escritas directamente en el docker-compose"*.
- **Causa:** el compose declaraba `POSTGRES_PASSWORD: ${...}` y `DB_PASSWORD: ${...}`. El valor venía del `.env`, pero la variable de contraseña quedaba visible en el archivo.
- **Solución:** las credenciales se cargan con `env_file: .env` y la plantilla `.env.example` deja la clave vacía. En CI la clave se genera aleatoriamente en cada ejecución; en Jenkins sale del almacén de credenciales.
- **Prevención:** `git grep -ni password -- '*.yml'` en la revisión; `.env` siempre en `.gitignore`.
- **Evidencia:** commit `a60fc36`.

### 3. El motor Docker estaba apagado
- **Síntoma:** `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine`. Jenkins no respondía (HTTP 000) porque también corre en Docker.
- **Causa:** después de reiniciar el equipo, Docker Desktop no se había iniciado. Pasó el 9-nov, el 23-nov y el 7-dic.
- **Solución:** iniciar Docker Desktop y esperar a que el motor responda (`docker version`). Jenkins arrancó solo gracias a `restart: unless-stopped` y conservó su historial gracias al volumen `jenkins_home`.
- **Prevención:** activar *"Start Docker Desktop when you sign in"*. Antes de trabajar, verificar con `docker version` y `docker compose ls`.

### 4. Al cambiar la contraseña con el volumen existente, la base no aceptaba la nueva
- **Síntoma:** al sacar la contraseña del código y definir una clave nueva en el `.env` (9-nov), la base de datos existente iba a seguir con la clave anterior.
- **Causa:** PostgreSQL solo aplica `POSTGRES_PASSWORD` la primera vez que inicializa el volumen `db_data`. Cambiar la variable no cambia la clave de una base ya creada.
- **Solución:** se recreó el volumen (`docker compose down -v`). El respaldo previo falló porque los contenedores aún no respondían y el comando continuó, así que se perdieron los datos de prueba, que se recargaron con el *seed*.
- **Prevención:** descargar y **verificar** el respaldo antes de `down -v`, o cambiar la clave con `ALTER USER … PASSWORD …` dentro de la base, sin borrar el volumen.

### 5. El equipo se suspendió en medio de un build de Jenkins
- **Síntoma:** un build de Jenkins figuró con 42 minutos de duración; los normales tardan entre 1 y 2 minutos.
- **Causa:** el portátil entró en suspensión (Modern Standby) mientras la etapa `docker compose up` esperaba a la base de datos. El registro de eventos de Windows lo confirma.
- **Solución:** se repitió la secuencia de builds con el equipo despierto todo el tiempo, y los tiempos volvieron a ser de 1 a 2 minutos.
- **Prevención:** un plan de energía sin suspensión mientras Jenkins trabaja. En producción, Jenkins debe ir en un servidor dedicado. Los servicios en la nube no tienen este problema.

### 6. CircleCI rechazó el reporte JUnit
- **Síntoma:** en el primer pipeline de CircleCI, el paso *Uploading test results* falló con `invalid testsuites element: testcase`.
- **Causa:** el reporte JUnit de Node.js ponía las pruebas directamente dentro de `<testsuites>`, sin `<testsuite>`. Jenkins lo aceptaba, pero CircleCI es más estricto.
- **Solución:** se agruparon las pruebas con `describe()`. Ahora el reporte trae `<testsuite>` y CircleCI registra las 21 pruebas.
- **Prevención:** validar los reportes en todos los servicios cuando se agrega uno nuevo.
- **Evidencia:** commit `a82f099`; CircleCI job 1 (falla al subir resultados) frente a job 3 (resultados aceptados).

### 7. GitHub Actions advertía que Node.js 20 está obsoleto
- **Síntoma:** anotación de advertencia en la ejecución: *"Node.js 20 is deprecated … actions/checkout@v4"*.
- **Causa:** la versión 4 de la acción de checkout usa un entorno de Node.js obsoleto.
- **Solución:** se actualizó a `actions/checkout@v5`.
- **Prevención:** revisar las anotaciones de cada ejecución y actualizar las acciones con regularidad.
- **Evidencia:** commit `fca2d26`.

### 8. Git Bash convertía las rutas
- **Síntoma:** un script abría `http://localhost:8090C:/Program Files/Git/manage/credentials/` en lugar de `/manage/credentials/`. Los volúmenes `-v $(pwd):/app` tampoco se montaban bien.
- **Causa:** Git Bash (MSYS) convierte automáticamente los argumentos que empiezan por `/` en rutas de Windows.
- **Solución:** usar `MSYS_NO_PATHCONV=1` y `$(pwd -W)` para los volúmenes.
- **Prevención:** documentarlo en el README para quienes trabajan en Windows, o usar PowerShell o WSL.

### 9. El primer pipeline de CircleCI no publicó las imágenes
- **Síntoma:** el job `publicar-imagenes` duró 2 segundos y Docker Hub no tenía imágenes.
- **Causa:** el pipeline se ejecutó al conectar el proyecto, antes de crear las variables `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`. El script lo detecta y omite la publicación.
- **Solución:** crear las variables en *Project Settings → Environment Variables*. Con el siguiente push se publicaron `1.2.0` y `sha-a82f099`.
- **Prevención:** configurar las variables antes del primer push, o ejecutar *Rerun workflow* después de configurarlas.

### 10. Un token de Docker Hub quedó expuesto
- **Síntoma:** el token de acceso se compartió en texto plano durante la configuración.
- **Causa:** se copió el bloque completo que muestra Docker Hub al crear el token (usuario + token).
- **Solución:** el 7 de diciembre de 2026 se revocó ese token en Docker Hub (*Personal access tokens → Delete*), se generó uno nuevo y se pegó directamente en la variable cifrada `DOCKERHUB_TOKEN` de CircleCI, sin compartirlo.
- **Prevención:** los tokens solo van al almacén de secretos del servicio (CircleCI, Jenkins Credentials, GitHub Secrets). Si se exponen, se revocan de inmediato.
- **Evidencia:** el token expuesto ya no existe en Docker Hub; CircleCI usa el nuevo token desde su variable cifrada.
