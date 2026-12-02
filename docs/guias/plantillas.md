# Apps desde plantillas

Las **Plantillas** crean una app lista para usar a partir de una imagen conocida: pgAdmin, phpMyAdmin, Grafana, n8n, Wiki.js y muchas más. Sirven para herramientas de apoyo a tu proyecto, como administrar la base de datos o revisar métricas.

## Cómo crear una

1. En el menú lateral, abre **Plantillas** y busca la que necesitas.
2. Elige el **Pipeline** y la **Fase** donde quieres crearla y pulsa **Instalar**.
3. Se abre el formulario de **Crear app** con los datos de la plantilla. Revisa sobre todo:
   - El **nombre** de la app.
   - Las **variables de entorno**: muchas plantillas traen usuarios y contraseñas de ejemplo (`example`, `changeme`...). **Cámbialas siempre** antes de crear la app.
   - El **Puerto del contenedor** (ver más abajo).
4. Pulsa **Crear** y sigue el inicio en el **mapa de la app**.

Las plantillas no traen comprobación de estado. Si quieres usarla, actívala después de comprobar que la app responde.

## El puerto de algunas plantillas viene mal

Algunas plantillas indican un puerto distinto al que realmente usa su imagen. La app arranca, pero no responde y el mapa la muestra como **Aún no responde**. Antes de crear la app, corrige el **Puerto del contenedor**:

| Plantilla | Puerto de la plantilla | Puerto correcto |
|---|---|---|
| pgAdmin | `80` | `8080` |
| Uptime Kuma | `8080` | `3001` |
| code-server | `8080` | `8443` |

Si la app ya está creada, edítala, cambia el puerto y guarda.

## Plantillas que necesitan otra base de datos

Algunas herramientas (por ejemplo Umami, BookStack o Mongo Express) necesitan una base de datos propia. Si no la tienen, se caen al iniciar y los **Registros** muestran que no pueden conectarse. Agrégales el [complemento](../despliegue.md) que corresponda o configura sus variables para que usen una base existente.

## Conectar pgAdmin a tu base de datos

1. Crea pgAdmin desde **Plantillas**, cambia `PGADMIN_DEFAULT_EMAIL` y `PGADMIN_DEFAULT_PASSWORD` y deja el puerto en `8080`.
2. Entra a pgAdmin con ese correo y contraseña.
3. Registra un servidor nuevo con los datos de **Cómo conectarse** del complemento PostgreSQL de tu app: el host es `[tu-app]-postgres` y el puerto `5432`.

pgAdmin debe estar en el **mismo pipeline y fase** que la base de datos para poder alcanzarla.

## Si la app no levanta

Si en los **Registros** aparece `Read-only file system`, la app se creó con el sistema de archivos en solo lectura. Edítala, abre **Configuración avanzada de la aplicación** → **Seguridad**, desactiva **Sistema de archivos raíz de sólo lectura** y guarda. Para cualquier otro error, sigue [Mi app no levanta](mi-app-no-levanta.md).
