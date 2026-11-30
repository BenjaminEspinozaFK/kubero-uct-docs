# Cronjobs

Un Cronjob ejecuta una tarea periódica en un contenedor, por ejemplo un proceso de limpieza o un cálculo programado. No necesita mantener una app web atendiendo solicitudes.

## Dónde configurarlos

En **Crear app** o **Editar app**, abre **Cronjobs** y pulsa **+**. Este panel no requiere la configuración avanzada.

![Panel de Cronjobs con programación, imagen y comando](../imagenes/app-cronjobs.png)

## Campos

| Campo | Explicación |
|---|---|
| Nombre | Identificador de la tarea; usa un nombre único sin espacios. |
| Programación | Expresión cron de cinco campos: minuto, hora, día del mes, mes y día de la semana. |
| Imagen | Imagen y etiqueta que ejecutarán la tarea. |
| Comando | Programa y argumentos que se ejecutan dentro de esa imagen. |
| − | Retira la tarea del formulario. |

## Pasos y ejemplo

1. Agrega una tarea llamada `saludo-diario`.
2. Usa `0 3 * * *` para ejecutarla diariamente a las 03:00, según la zona horaria del controlador.
3. Selecciona una imagen que incluya el programa necesario, por ejemplo `busybox:1.36`.
4. Introduce este comando:

~~~sh
/bin/sh -c "echo tarea-del-curso"
~~~

5. Guarda y verifica los Jobs y sus registros cuando se cumpla la programación.

Las comillas dobles o simples agrupan un argumento en el campo **Comando**: `sh -c` recibe todo lo que va entre comillas como un solo argumento, así que puedes encadenar comandos con `|` o `&&`. Si necesitas comillas dentro del comando, usa simples por fuera y dobles por dentro (o al revés). Para una tarea real, usa una imagen que incluya tu script y sus dependencias. Consulta el [formato de CronJob de Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/).

## Variables y recursos de la app

Cada tarea recibe las mismas [variables de entorno](variables-de-entorno.md) que la app, además de `PROC_TYPE=cronjob`. Así puede usar, por ejemplo, la `DATABASE_URL` del backend sin escribir la contraseña en el comando. Con una imagen que incluya `psql`, como `postgres:17`:

~~~sh
sh -c 'psql "$DATABASE_URL" -c "DELETE FROM sesiones WHERE expira < now()"'
~~~

La tarea también usa el **tamaño de pod** de la app: tiene sus mismos límites de CPU y memoria. Si se queda sin memoria, Kubernetes la detiene, igual que a la app.

## Limitaciones

El nombre aparece como solo lectura al editar una app existente. El formulario no expone zona horaria, política de concurrencia ni un botón para ejecutar inmediatamente. La tarea se guarda con política de reinicio `OnFailure`.

La validación del campo no garantiza que cualquier expresión aceptada sea válida en Kubernetes: usa cinco campos y verifica el resultado. Una tarea periódica no corre dentro del contenedor web ni comparte sus archivos: recibe sus variables, pero no sus volúmenes.
