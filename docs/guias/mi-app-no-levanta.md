# Mi app no levanta

Cuando una app no funciona, empieza siempre por el **mapa de la app**: abre la app y quédate en la pestaña **Resumen**. El mapa marca en rojo la pieza que falla y explica qué hacer.

## 1. "No se pudo desplegar la app"

Si arriba del mapa aparece este aviso, Kubernetes **rechazó la configuración** de la app y no se creó ningún pod. Abre **Ver el error completo** para leer el motivo.

Casi siempre se debe a un cambio reciente con un valor inválido. Edita la app, revisa lo último que cambiaste y vuelve a guardar. Si no entiendes el mensaje, compártelo con tu profesor o con quien administra Kubero.

## 2. El pod está en rojo

Cada pod del mapa muestra su estado y, si falla, por qué:

| Estado en el mapa | Qué significa | Qué hacer |
|---|---|---|
| **Se cae al iniciar** | La app arranca y termina con un error, una y otra vez. | Pulsa **Ver registros**: las últimas líneas muestran el error. |
| **Se queda sin memoria** | La app usa más memoria que la que permite su tamaño de pod y Kubernetes la reinicia. | Edita la app y elige un **tamaño de pod** mayor, o reduce lo que consume. |
| **No se pudo descargar la imagen** | El nombre o la etiqueta de la imagen no existen, o la imagen es privada. | Revisa la imagen y que el paquete sea [público](../despliegue.md#ultimo-paso-—-hacer-publica-la-imagen). |
| **Falta configuración** | El contenedor usa una variable o un secreto que no existe. | Pulsa **Ver eventos** para ver cuál falta. |
| **Aún no responde** | El contenedor corre, pero no pasa el chequeo de salud. | Revisa que el **puerto** de la app sea el que escucha tu servidor y la [comprobación de estado](../extras/health-checks.md). |
| **Esperando lugar en el clúster** / **Sin memoria o CPU disponible** | Kubernetes no encuentra dónde ejecutar el pod. | Prueba con un tamaño de pod más chico o avisa a quien administra Kubero. |

Aunque un pod ya esté funcionando, el mapa avisa si **su último reinicio fue por falta de memoria**: es una señal de que el tamaño de pod queda justo.

## 3. La base de datos

En el mapa, el addon de PostgreSQL muestra si está listo. Si la app no logra conectarse:

1. En el addon, abre **Cómo conectarse** y compara cada dato con tu variable `DATABASE_URL`.
2. Revisa los registros de la app y busca el error en la tabla de [errores comunes](../despliegue.md#errores-comunes-y-como-resolverlos).
3. Si la app responde pero las rutas fallan con `relation "..." does not exist`, faltan las migraciones: sigue [FastAPI + PostgreSQL](fastapi-postgres.md) o [Node + PostgreSQL](node-postgres.md).

## 4. Antes de pedir ayuda

Ten a mano:

- El aviso o el estado que muestra el mapa.
- Las últimas líneas de los **Registros** y, si el mapa lo sugiere, los **Eventos**.
- Lo último que cambiaste en la app o en tu código.

Con eso, la mayoría de los problemas se resuelven en una sola respuesta.
