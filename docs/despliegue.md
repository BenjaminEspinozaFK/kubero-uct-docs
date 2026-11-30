# Crear pipeline, apps, base de datos y variables

Sigue este recorrido: preparar el repositorio en GitHub, construir y publicar las imágenes, crear el pipeline, desplegar el backend, agregar su base de datos y variables, y desplegar el frontend. Luego conecta el frontend con el backend (routing), prueba el proyecto y revisa su monitoreo antes de activar [Autodeploy](autodeploy.md).

Antes de empezar, sigue [Primeros pasos](primeros-pasos.md) para ingresar a Kubero y confirmar que perteneces al equipo del proyecto.

## Preparar tu Repositorio en GitHub

Kubero descarga imágenes desde **GitHub Container Registry (ghcr.io)**. Para que funcione, tu repositorio necesita dos cosas:

1. **Un `Dockerfile`** que describa cómo construir la imagen de tu app
2. **Un workflow de GitHub Actions** que construya y suba la imagen a `ghcr.io` automáticamente

::: danger Importante: necesitas un Dockerfile
Tu repositorio debe incluir un **`Dockerfile`** que describa cómo construir la imagen de tu app. Sin él, el workflow de construcción de esta guía no podrá generar la imagen para desplegarla en Kubero.
:::

### Agregar el workflow de GitHub Actions

Crea el archivo `.github/workflows/docker-build.yml` en tu repositorio con este contenido:

```yaml
name: Docker Build

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Usar tu usuario en minúsculas
        id: owner
        run: echo "lc=${GITHUB_REPOSITORY_OWNER,,}" >> "$GITHUB_OUTPUT"

      - name: Build and push image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ steps.owner.outputs.lc }}/nombre-de-tu-imagen:latest
```

> Cambia `nombre-de-tu-imagen` por el nombre que quieras darle. Si tu proyecto tiene frontend y backend separados, necesitarás un job por cada uno apuntando al Dockerfile correspondiente.
>
> El paso "Usar tu usuario en minúsculas" es necesario porque ghcr.io exige que el nombre de la imagen sea todo en minúsculas — si tu usuario de GitHub tiene mayúsculas (ej. `TuUsuario`), el workflow falla con `repository name must be lowercase` sin este paso.

Después de hacer `git push`, GitHub Actions construirá y publicará la imagen automáticamente. Puedes ver el progreso en la pestaña **"Actions"** de tu repositorio.

![Workflow de GitHub Actions completado exitosamente](imagenes/03-actions-workflow-exitoso.png)

---

### Último paso — Hacer pública la imagen

En el flujo de estas guías, las imágenes en ghcr.io deben ser públicas para que el clúster pueda descargarlas sin credenciales adicionales. Publicar el repositorio no hace pública automáticamente su imagen.

1. Ve a `https://github.com/TU-USUARIO?tab=packages`
2. Haz clic en el nombre de la imagen
3. Ve a **"Package settings"** (esquina inferior derecha)
4. En la sección "Danger Zone", haz clic en **"Change visibility"** → **"Public"**
5. Repite para cada imagen del proyecto (frontend, backend, etc.)

![Package settings con opción de cambiar visibilidad a pública](imagenes/04-package-settings-visibilidad.png)

Con las imágenes publicadas y accesibles, continúa con la creación del pipeline. Como en la demo, primero prepara las imágenes y después configura las apps en Kubero.

## Crear un Pipeline

Un **pipeline** agrupa las aplicaciones de un proyecto y establece qué equipos tienen acceso.

### Pasos

1. En **Pipelines**, haz clic en **Nuevo pipeline**.

![Pipeline encontrado mediante la búsqueda](imagenes/pipeline-filtrado.png)

2. Completa los campos:

| Campo | Qué ingresar |
|---|---|
| **Nombre** | Identificador del proyecto, por ejemplo `taller-web-2024`. |
| **Acceso de equipo** | El equipo de tu grupo o trabajo individual creado por el profesor. |
| **Dominio (FQDN)** | Ingresa `inf.uct.cl`. |
| **Fases** | Activa **Production** y selecciona el contexto de clúster ofrecido para esa fase. |

![Formulario actual de pipeline con acceso de equipo, dominio y fases](imagenes/pipeline-formulario-actual.png)

::: warning Importante
Selecciona al menos el equipo del proyecto. El equipo debe existir y tener sus miembros asignados; escribir un nombre no incorpora personas automáticamente. La captura muestra la disposición del formulario antes de completar todos los campos.
:::

3. Haz clic en **Crear pipeline**.
4. Busca el pipeline creado y ábrelo.

![Pipeline encontrado mediante la búsqueda](imagenes/pipeline-filtrado.png)


## Crear una App y hacer tu primer despliegue

### Paso 1 — Agregar una App al Pipeline

Dentro del pipeline, pulsa **Nueva app** en la fase `production`. Configura frontend y backend como aplicaciones independientes. Si tu proyecto usa ambos, comienza por el backend y completa su base de datos y variables antes de crear el frontend.

![Vista de aplicaciones de un pipeline vacío](imagenes/pipeline-aplicaciones-vacio.png)

### Paso 2 — Configurar la App

| Campo | Descripción | Ejemplo |
|---|---|---|
| **Nombre de la app** | Identificador del servicio; usa un nombre sencillo en minúsculas. | `frontend` |
| **Puerto del contenedor** | Puerto real del proceso dentro de la imagen. | `80` para Nginx; `3000` para un backend que escucha allí. |
| **Dominio** | Subdominio donde estará accesible tu app | `mi-app.inf.uct.cl` |
| **SSL** | Actívalo para configurar HTTPS en ese dominio. | Activado para una app pública del curso. |

![Formulario actual con nombre, puerto, dominio y SSL](imagenes/app-formulario-actual.png)

> **Sobre el dominio:** Debe ser único en la plataforma. Si `mi-app.inf.uct.cl` ya está en uso, elige algo diferente como `taller2024.inf.uct.cl`. Cualquier subdominio de `*.inf.uct.cl` es válido.

**Añadir dominio** incorpora otros hosts a la misma app. Para un servicio interno, deja los dominios vacíos y consulta [App interna sin exposición pública](#app-interna-sin-exposicion-publica-imagen-custom).

En **Despliegue**, completa directamente la imagen y la etiqueta.

| Campo | Valor de ejemplo |
|---|---|
| **Imagen del contenedor** | `ghcr.io/tu-usuario/nombre-imagen`, sin la etiqueta. |
| **Etiqueta (Tag)** | `latest` o la versión que publicaste. |

> El nombre exacto de la imagen lo encuentras en `https://github.com/TU-USUARIO?tab=packages`. Copia el nombre tal como aparece.

![Sección de despliegue con imagen y etiqueta](imagenes/app-imagen-contenedor.png)

El **Comando** aparece al tener la configuración avanzada activada; conserva el comando original de la imagen si no necesitas reemplazarlo.

### Paso 3 — Guardar y esperar

1. Pulsa **Crear app** al crearla o **Actualizar** al editarla.
2. Vuelve a la tabla del pipeline. Mientras se prepara el despliegue puede mostrar **Métricas no disponibles**.
3. En 1-2 minutos aparecerá el nombre del pod junto con valores de **CPU** y **Memory** eso indica que la app está corriendo correctamente. Si faltan datos, revisa también **Resumen**, **Registros** y **Eventos** dentro de la app: una métrica ausente no demuestra por sí sola que la app esté detenida.

![Aplicación recién creada sin métricas disponibles](imagenes/app-iniciando-actual.png)

![Aplicaciones con pod, CPU y memoria](imagenes/app-recursos-actual.png)

El tiempo de inicio depende de la imagen, sus recursos y el clúster. Si no arranca, consulta [Errores comunes](#errores-comunes-y-como-resolverlos).

### Paso 4 — Acceder a tu App

Tu app está disponible en la URL con el dominio configurado. Por ejemplo:

~~~text
https://mi-app.inf.uct.cl
~~~

Comprueba que responde y que el puerto coincide con el de la imagen.

## Agregar una Base de Datos (Addon PostgreSQL)

Los **Complementos** permiten incorporar servicios como PostgreSQL a tu aplicación. En el flujo del curso, la base de datos se usa por su servicio interno; no necesita un dominio público.

### Cómo agregar el Addon

1. Abre la app que necesita la base de datos (ej: server) y pulsa el lápiz para editarla.

![Aplicación recién creada sin métricas disponibles](imagenes/app-recursos-actual.png)

2. Busca **Complementos** y pulsa **Agregar addon** o el botón **+**.
3. Selecciona **PostgreSQL** y completa el formulario ofrecido por la plantilla.

![Complemento PostgreSQL en el formulario actual de la app](imagenes/app-complementos-actual.png)


| Campo | Descripción | Ejemplo |
|---|---|---|
| **PostgreSQL Instance Name** | Identificador del addon | `postgres` |
| **Version/Tag** | Versión de PostgreSQL | `16-alpine` |
| **Postgres Password** | Contraseña del usuario administrador de la DB | `mi-password-seguro` |
| **Additional Username** | Usuario adicional para tu app | `mi_usuario` |
| **Additional User Password** | Contraseña de ese usuario | `mi-password-seguro` |
| **Database Name** | Nombre de la base de datos | `mi_base_de_datos` |
| **Storage Class** | Tipo de almacenamiento en el cluster | Deja el valor por defecto que aparece en el formulario |
| **CPU Request** / **CPU Limit** | CPU reservada para la base y máximo que puede usar | `50m` / `500m` |
| **Memory Request** / **Memory Limit** | Memoria reservada y máximo; si lo supera, la base se reinicia | `128Mi` / `512Mi` |

> **Importante:** En cada campo escribe **solo el valor**, no el nombre de la variable.
> - ❌ Incorrecto: `POSTGRES_PASSWORD=mi-password-seguro`
> - ✅ Correcto: `mi-password-seguro`


> El formulario muestra los campos vacíos listos para completar. Los valores por defecto (`postgres`, `17.6`, `8Gi`, `ReadWriteOnce` y los de CPU y memoria) pueden dejarse como están en la mayoría de los casos. La CPU y la memoria solo se eligen al crear el complemento; más detalles en [Recursos](extras/recursos.md#recursos-de-los-complementos). Los campos sensibles como **Postgres Password**, **Additional Username**, **Additional User Password** y **Database Name** deben completarse con los valores específicos de tu proyecto.


4. Guarda la configuración del complemento y pulsa **Actualizar** en la app.
5. Configura la conexión del backend en sus variables de entorno, como se indica a continuación, y comprueba los registros.

### Nombre del servicio de la base de datos

Con el nombre por defecto (`postgres`), Kubero crea el servicio de PostgreSQL como **`[nombre-de-tu-app]-postgres`**. Por ejemplo, si tu app se llama `server`, el servicio se llama `server-postgres`.

Si le das otro nombre al addon, el servicio depende de si ese nombre contiene la palabra `postgres`:

| App | Nombre del addon | Servicio (hostname) |
|---|---|---|
| `server` | `postgres` (por defecto) | `server-postgres` |
| `server` | `db2` | `server-db2-postgres` |
| `server` | `reportes-postgres` | `server-reportes-postgres` |

Kubero muestra el host en la tarjeta del complemento (**Host para conectarse**) y en el formulario al crearlo, así que no hace falta deducirlo.

Este nombre es el **hostname** que debes usar en tu aplicación para conectarte a la base de datos:

```
postgres://mi_usuario:mi-password@server-postgres:5432/mi_base_de_datos
```

> La base de datos creada como addon nunca tiene una URL pública. Solo tu backend puede acceder a ella usando el nombre de servicio interno.

> El addon no usa TLS. Si tu backend exige `sslmode=require` o `sslmode=verify-full`, la conexión fallará: usa `sslmode=disable` con el addon o, si tu proyecto necesita cifrar la conexión, sigue [PostgreSQL con TLS](extras/postgres-tls.md).

## Variables de Entorno

Las variables separan configuración y código. La guía completa está en [Extras → Variables de entorno](extras/variables-de-entorno.md).

### Cómo agregar variables

1. Edita la app en Kubero (ícono lápiz ✏️) y abre **Variables de entorno**.
2. Agrega pares de nombre y valor o importa un archivo `.env`.
3. Revisa los valores y pulsa **Actualizar**.
4. Comprueba que el despliegue usa la nueva configuración.

![Variables de entorno con campos de nombre, valor e importación de archivo](imagenes/app-variables-entorno2.png)

::: warning Configuración sensible
No publiques contraseñas ni claves en Git o en las variables del frontend que se incorporan al navegador. Los valores de conexión de estas guías son ejemplos; reemplázalos con los datos del proyecto.
:::

### Conectar el backend con PostgreSQL

Kubero no agrega automáticamente la conexión del complemento a las variables de tu app. En **Variables de entorno** del backend, crea `DATABASE_URL` con los datos configurados en el addon:

~~~env
DATABASE_URL=postgres://mi_usuario:CONTRASENA_DEL_PROYECTO@server-postgres:5432/mi_base_de_datos
~~~

Reemplaza usuario, contraseña y nombre de base por los del complemento. El host debe coincidir con el que muestra la tarjeta del complemento: con el nombre por defecto y una app llamada `server2`, es `server2-postgres`. Guarda con **Actualizar** y revisa los registros del backend para confirmar la conexión.

### Datos de conexión y respaldo de la base

En la pestaña **Resumen** de la app, el mapa muestra el addon de PostgreSQL. Abre **Cómo conectarse** para ver el host, el puerto, la base, el usuario y una URL lista para copiar con **Copiar URL**. La contraseña no se muestra: en la URL aparece como `<PASSWORD>` y la reemplazas por la que definiste en el addon.

Con permiso para editar la app, el addon también muestra **Descargar respaldo**. Descarga un volcado de la base (`pg_dump`) en un archivo `.sql`, que puedes restaurar con `psql`. Úsalo antes de eliminar el addon: al eliminarlo se borran sus datos. Cada descarga queda registrada en la **Actividad**.

::: warning Datos personales
El respaldo contiene todos los datos de la base. Guárdalo en un lugar privado y no lo subas al repositorio.
:::

Si la app no se conecta o no levanta, sigue [Mi app no levanta](guias/mi-app-no-levanta.md). Para proyectos con migraciones, revisa las guías de [FastAPI + PostgreSQL](guias/fastapi-postgres.md) y [Node + PostgreSQL](guias/node-postgres.md).

## Crear el frontend

Una vez que el backend se conecte a su base de datos, crea la app del frontend en el mismo pipeline siguiendo los pasos anteriores, con su propia imagen, puerto y dominio. Después conecta ambas apps como se indica a continuación.

## Routing entre servicios (Frontend + Backend)

En aplicaciones donde el frontend (React, Vue, etc.) y el backend están separados, el frontend necesita saber cómo llegar al backend para hacer llamadas a la API.

### La solución en Kubero UCT: dominios separados

La forma correcta en esta plataforma es darle a cada servicio su **propio dominio** en Kubero. Así el frontend llama directamente al dominio público del backend — sin configuraciones especiales de nginx ni acceso al cluster.

**Ejemplo:**
| App | Dominio en Kubero |
|---|---|
| Frontend | `mi-proyecto.inf.uct.cl` |
| Backend | `api-mi-proyecto.inf.uct.cl` |

El frontend hace sus llamadas API directamente a `https://api-mi-proyecto.inf.uct.cl` desde el código.

### Revisar los dominios de las apps

Comprueba que las apps que creaste dentro del pipeline tengan dominios distintos:

- App `frontend` → Domain: `mi-proyecto.inf.uct.cl`
- App `backend` → Domain: `api-mi-proyecto.inf.uct.cl`

Activa SSL en ambas apps para acceder por HTTPS desde sus respectivos dominios.

### Configurar la URL del backend en el frontend

Como en la demo, copia el dominio real del backend y úsalo como `API_URL` en `client/app.js` si tu proyecto define allí la conexión.

Para un frontend construido con Vite:

~~~env
VITE_API_URL=https://api-mi-proyecto.inf.uct.cl
~~~

Las variables `VITE_*` se incorporan durante la **construcción** del frontend. Si tu imagen sirve archivos estáticos, agregarlas únicamente al contenedor en ejecución no cambia esos archivos: incorpora el valor al build y publica una nueva imagen, o usa la configuración de runtime que implemente tu proyecto. Consulta [Variables de entorno en Vite](https://vite.dev/guide/env-and-mode.html).

~~~javascript
const API_URL = import.meta.env.VITE_API_URL

const response = await fetch(API_URL + '/users/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email, password })
})
~~~

Para este recorrido usa dominios separados. Si tu proyecto necesita un proxy `/api/` en el frontend, configura explícitamente el `nginx.conf` de su imagen para dirigir las peticiones al servicio interno del backend. Revisa también [CORS](extras/cors.md) si el navegador bloquea las peticiones entre dominios.

### Reconstruir, redesplegar y probar

1. Guarda el cambio de la URL de la API, crea un commit y haz `git push`.
2. Espera a que termine el workflow de construcción en **Actions** de GitHub.
3. Redespliega el frontend manualmente en Kubero para usar la nueva imagen. En este punto todavía no necesitas Autodeploy.
4. Abre el dominio del frontend y prueba una operación que use el backend y la base de datos, como crear y borrar una tarea en la demo.
5. Si el navegador sigue mostrando una versión anterior, recarga con `Ctrl+Shift+R`.

## Monitorear tu Despliegue

### Estado de la App


![Tabla actual de aplicaciones, despliegue y recursos](imagenes/app-recursos-actual.png)

Revisa pod, CPU y memoria cuando estén disponibles. **Métricas no disponibles** puede indicar que aún no hay mediciones; verifica **Resumen** y **Eventos** antes de concluir que el servicio está detenido.
### Ver Logs en Tiempo Real

1. Abre la aplicación desde la tabla del pipeline.
2. Selecciona **Registros**.
3. Usa **Abrir registros** si aparece ese botón.
4. Elige el origen disponible: **Run** para la app o **Addons** para sus complementos.

![Pestaña actual de registros con vista Run y Addons](imagenes/app-registros-actual.png)

Los registros ayudan a diagnosticar inicio, conexión y fallos de la aplicación. En la demo, el backend confirma `Conectado a la base de datos.` y `Servidor escuchando en el puerto 3000`; en tu proyecto, busca los mensajes equivalentes.

### Acceder a la consola del pod

Dentro de la aplicación, abre **Acciones → Abrir Consola** para acceder a la consola del pod. Desde allí puedes ejecutar comandos de tu aplicación, como migraciones de la base de datos o tareas de diagnóstico, siempre que las herramientas necesarias estén incluidas en la imagen.

![Menú Acciones con la opción Abrir Consola enmarcada en rojo](imagenes/app-abrir-consola.png)

### Errores comunes y cómo resolverlos

| Error en logs | Causa | Solución |
|---|---|---|
| `Name does not resolve` | El hostname de la base de datos está mal escrito | Verifica que `POSTGRES_HOST` sea `[tu-app]-postgres` |
| `password authentication failed` | Las credenciales de la DB no coinciden | Revisa que `POSTGRES_USER` y `POSTGRES_PASSWORD` sean los mismos que configuraste en el addon |
| `connection refused` | Puerto equivocado o servicio no está corriendo | Verifica el puerto: `5432` para el addon (`[tu-app]-postgres`) y `80` para una [app interna](#app-interna-sin-exposicion-publica-imagen-custom) (`[app]-kuberoapp`) |
| `ImagePullBackOff` | Kubero no puede descargar la imagen | Verifica que la imagen en ghcr.io sea pública |
| `Read-only file system` al iniciar Nginx | Nginx necesita escribir directorios temporales y la raíz está en modo de solo lectura | Si aparece el error de la demo sobre `/var/cache/nginx/client_temp`, desactiva `readOnlyRootFilesystem` en la [configuración de seguridad](extras/seguridad.md) del frontend y redespliega |
| `CrashLoopBackOff` | La app inicia y falla repetidamente | Lee los logs para ver el error específico |

Cuando el proyecto funcione con despliegues manuales y hayas comprobado sus registros, continúa con [Autodeploy](autodeploy.md). Las secciones siguientes cubren servicios internos y configuración adicional si tu proyecto los necesita.

## (EXTRA) App Interna sin Exposición Pública (Imagen Custom) {#app-interna-sin-exposicion-publica-imagen-custom}

Puedes desplegar una imagen personalizada como app interna, por ejemplo una base de datos con extensiones que el complemento disponible no incluya.

### ¿Cuándo usar esto?

| Caso | Ejemplo |
|---|---|
| Base de datos con extensiones | Una imagen de PostgreSQL con extensiones de tu proyecto. |
| Servicio de caché o mensajería | Redis u otro servicio accesible desde el backend. |
| Contenedor sin servidor HTTP | Proceso interno que no necesita ingress público. |

### Cómo crear una app interna

| Campo | Qué hacer |
|---|---|
| **Dominio** | Obligatorio: Kubero no crea apps sin dominio. Usa uno de un solo nivel bajo `inf.uct.cl`, por ejemplo `mi-db-proyecto.inf.uct.cl`. |
| **Imagen del contenedor** | Imagen del servicio preparada para tu proyecto. |
| **Etiqueta (Tag)** | Versión compatible con tu aplicación. |
| **Puerto del contenedor** | Puerto real, por ejemplo `5432` para PostgreSQL. |
| **Réplicas web** | Habitualmente `1` para un servicio de una sola instancia. |

Configura las variables que requiere esa imagen y, si guarda datos, un volumen en la ruta de datos correcta.

El dominio solo atiende HTTP. Un servicio que no habla HTTP, como PostgreSQL o Redis, no queda accesible por ese dominio: las otras apps lo usan por su servicio interno. Si el servicio sí atiende HTTP y no debe usarse desde afuera, protégelo en su propio código o con [Autenticación básica](extras/autenticacion-basica.md).


### Desactivar Health Checks

Las comprobaciones de estado de Kubero son HTTP, así que fallan en contenedores que no son servidores HTTP (como Postgres o Redis). Vienen desactivadas al crear la app: déjalas así.

1. Activa **Configuración avanzada de la aplicación** y abre **Comprobaciones de estado**.
2. Revisa que el interruptor esté desactivado.

Si quedan activadas, Kubero reiniciará el contenedor una y otra vez porque sus peticiones HTTP al puerto del contenedor fallan.

### Cómo conectarse desde otra app

Cada app tiene un servicio interno llamado `[nombre-de-app]-kuberoapp`. Ese servicio publica el puerto del contenedor en el **puerto `80`**: aunque PostgreSQL escuche en el `5432` dentro del contenedor, las otras apps se conectan al `80`.

~~~env
# Ejemplo: servicio de una app interna llamada mi-db
DATABASE_URL=postgres://usuario:CONTRASENA_DEL_PROYECTO@mi-db-kuberoapp:80/mi_base_de_datos
~~~

Registra la conexión en las variables del **backend**, no en el código público del frontend.

### Ejemplo completo: Apache AGE (Postgres para grafos)

Si tu proyecto necesita una imagen como `apache/age`, comprueba la etiqueta disponible y las instrucciones de esa imagen. Configura un nombre como `age-db`, puerto `5432` y un dominio como `age-db-proyecto.inf.uct.cl`.

Define `POSTGRES_USER`, `POSTGRES_PASSWORD` y `POSTGRES_DB` según la imagen y monta almacenamiento en su ruta de datos. No asumas que todas las imágenes de PostgreSQL usan la misma ruta o usuario.

~~~env
DATABASE_URL=postgres://mi_usuario:CONTRASENA_DEL_PROYECTO@age-db-kuberoapp:80/mi_grafo_db
~~~

Si además necesitas que la conexión con la base vaya cifrada, sigue [PostgreSQL con TLS](extras/postgres-tls.md).

### ⚠️ Almacenamiento: las apps internas NO guardan datos por defecto

Una app nueva no tiene volúmenes: lo que guarde dentro del contenedor es **efímero**. Si el pod se reinicia — por una actualización, un error, o porque el nodo lo reprograma — **todo lo que hayas guardado dentro del contenedor se pierde**.

Esto es distinto de los **Addons** (como el PostgreSQL de la primera sección de esta página), que crean su almacenamiento automáticamente y sobreviven a un reinicio.

| Tipo de recurso | ¿Tiene almacenamiento persistente? | Dónde se configura |
|---|---|---|
| Addon (PostgreSQL, MySQL, MongoDB, Redis, etc.) | ✅ Sí, por defecto | Campos de almacenamiento en el formulario del addon |
| App normal (imagen custom) | ❌ No, por defecto | Sección **Volúmenes** del formulario de la app |

**¿Cuándo importa esto?**

- Si tu servicio interno es una base de datos de un tipo que **sí** está entre los addons de Kubero (Postgres, MySQL, MongoDB, etc.), usa el addon en vez de una app custom — ya trae persistencia resuelta.
- Si usas una imagen que **no** es uno de esos addons (como el ejemplo de Apache AGE de arriba) y necesita guardar datos entre reinicios, agrégale un volumen en su ruta de datos (ver [Volúmenes](extras/volumenes.md)). Para una base de datos, usa el modo de acceso `ReadWriteOnce`.
- Al borrar la app también se borran sus volúmenes y los datos.


### Cómo verificar que la conexión interna funciona

Antes de conectar tu app real, puedes confirmar que el servicio interno responde. Entra a la consola web de tu app (o a una terminal con acceso al cluster) y prueba:

```bash
# ¿El puerto responde? (el servicio interno de una app usa el puerto 80)
nc -zv mi-db-kuberoapp 80

# ¿El nombre resuelve correctamente?
nslookup mi-db-kuberoapp
```

Si `nc` responde `open`, el servicio está activo y accesible por nombre desde tu proyecto. Si da `refused` o se queda esperando, revisa que el **Puerto del contenedor** coincida con el puerto real que usa tu imagen (por ejemplo `5432` para PostgreSQL).

## Configuración adicional

Activa **Configuración avanzada de la aplicación** cuando necesites sus controles adicionales. Cada tema tiene una guía en **Extras**:

- [Autenticación básica](extras/autenticacion-basica.md) y [Seguridad](extras/seguridad.md).
- [Redes](extras/redes.md), [CORS](extras/cors.md) y [Kubernetes](extras/kubernetes.md).
- [Variables de entorno](extras/variables-de-entorno.md), [Recursos](extras/recursos.md) y [Volúmenes](extras/volumenes.md).
- [Cronjobs](extras/cronjobs.md) y [Comprobaciones de estado](extras/health-checks.md).

Sigue primero el recorrido básico y configura solo las secciones necesarias para tu aplicación.

## Limitaciones Conocidas

Estas son limitaciones de la configuración actual de Kubero en la UCT que es importante conocer:

| Limitación | Descripción |
|---|---|
| **No hay build interno** | Kubero en la UCT no construye imágenes internamente. Siempre debes usar la estrategia "Container Image" con imágenes ya construidas en GitHub Actions y subidas a ghcr.io |
| **Dominio obligatorio** | Toda app necesita un dominio y Kubero le crea su ingress. Un servicio que no atiende HTTP (como PostgreSQL) no queda accesible por ese dominio: las otras apps lo usan por su servicio interno `[app]-kuberoapp` en el puerto `80` (ver [App interna sin exposición pública](#app-interna-sin-exposicion-publica-imagen-custom)) |
| **Solo imágenes públicas** | Kubero no descarga imágenes privadas: la imagen en ghcr.io debe ser pública. No incluyas contraseñas, claves ni archivos `.env` dentro de la imagen; pásalos por las variables de entorno de la app |
| **Health checks en PostgreSQL** | Las comprobaciones de estado de Kubero son HTTP y fallan en servicios que no hablan HTTP (como PostgreSQL). Vienen desactivadas: no las actives en esas apps (ver [Desactivar Health Checks](#desactivar-health-checks)) |
| **Sin TLS en el addon PostgreSQL** | El addon no cifra la conexión con la base. Si tu proyecto lo necesita, ver [PostgreSQL con TLS](extras/postgres-tls.md) |
| **Routing multi-servicio** | Si el frontend y el backend comparten el mismo dominio, el nginx del frontend debe estar configurado para hacer `proxy_pass` al servicio interno del backend. Esto debe hacerse en el `nginx.conf` de la imagen del frontend |
| **Addons fijos** | Los addons predefinidos (PostgreSQL, Redis, etc.) usan imágenes estándar. Si necesitas una imagen custom (ej: Apache AGE, PostGIS), debes crear una **app interna sin dominio público** en vez de usar el addon — ver [App interna sin exposición pública](#app-interna-sin-exposicion-publica-imagen-custom) |
