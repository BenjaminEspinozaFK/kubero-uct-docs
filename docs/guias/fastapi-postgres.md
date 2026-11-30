# FastAPI + PostgreSQL con migraciones

Esta guía es para un backend en **FastAPI** (o cualquier proyecto Python con SQLAlchemy) que usa **Alembic** para crear las tablas. Supone que ya sabes [crear el pipeline, la app y el addon de PostgreSQL](../despliegue.md).

## El problema: en Kubero nadie ejecuta las migraciones

En tu computador ejecutas `alembic upgrade head` a mano antes de levantar la API. En Kubero eso no pasa: la imagen solo arranca `uvicorn`, y la base del addon nace vacía. La API responde, pero cada ruta falla con:

```
psycopg2.errors.UndefinedTable: relation "cuentas" does not exist
```

La solución es que el contenedor ejecute las migraciones **cada vez que arranca**. `alembic upgrade head` no hace nada si no hay migraciones nuevas, así que es seguro repetirlo.

## 1. Script de arranque

Crea `entrypoint.sh` en la raíz del repositorio:

```sh
#!/bin/sh
set -e

# El addon de PostgreSQL es otro pod y puede tardar más en estar listo
python - <<'EOF'
import sys, time
from sqlalchemy import create_engine, text
from infrastructure.database import DATABASE_URL  # ajusta a tu proyecto

engine = create_engine(DATABASE_URL)
for intento in range(1, 31):
    try:
        with engine.connect() as conexion:
            conexion.execute(text("SELECT 1"))
        break
    except Exception:
        print(f"Esperando la base de datos ({intento}/30)...", flush=True)
        time.sleep(2)
else:
    sys.exit("No se pudo conectar a la base de datos")
EOF

alembic upgrade head
exec uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Cambia `infrastructure.database` y `app.main:app` por los módulos de tu proyecto.

## 2. Dockerfile

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
# si el archivo se editó en Windows, se quitan los finales de línea CRLF
RUN sed -i 's/\r$//' entrypoint.sh && chmod +x entrypoint.sh

EXPOSE 8000
CMD ["./entrypoint.sh"]
```

::: warning Windows
Si trabajas en Windows, el `sed` es necesario: un `.sh` guardado con finales de línea de Windows hace fallar el contenedor con `/bin/sh^M: not found`.
:::

Revisa que `.dockerignore` no excluya `alembic.ini` ni la carpeta `migrations/`.

## 3. La app en Kubero

| Campo | Valor |
|---|---|
| Imagen | La que publica tu workflow de GitHub Actions |
| Puerto | `8000` |
| Variable `DATABASE_URL` | `postgresql+psycopg2://USUARIO:CONTRASEÑA@HOST:5432/BASE` |

El host, el puerto, la base y el usuario aparecen en el **mapa de la app** (pestaña **Resumen**): en el addon de PostgreSQL, abre **Cómo conectarse** y copia la URL. Solo te falta reemplazar `<PASSWORD>` por la contraseña que definiste en el addon. El prefijo `postgresql+psycopg2://` (o `postgresql+psycopg://` si usas psycopg 3) le indica a SQLAlchemy qué controlador usar.

## 4. Comprobar

Después del despliegue, abre **Registros** de la app. Deberías ver algo así:

```
INFO  [alembic.runtime.migration] Running upgrade  -> ed9c2ed714f8, crea tablas iniciales
INFO:     Application startup complete.
```

Si quieres cargar datos de ejemplo, hazlo **una sola vez** desde **Acciones → Abrir consola**, por ejemplo con `python -m seeders.seed`. No lo pongas en el script de arranque: se ejecutaría en cada reinicio.

Con [Autodeploy](../autodeploy.md), cada migración nueva que subas a `main` se aplica sola al redesplegar.
