# Node + PostgreSQL

Esta guía es para un backend en **Node.js** (Express, NestJS u otro) que se conecta al addon de PostgreSQL. Supone que ya sabes [crear el pipeline, la app y el addon](../despliegue.md).

## 1. La conexión

La app recibe la conexión por una variable de entorno. En **Variables de entorno** del backend crea:

```env
DATABASE_URL=postgresql://USUARIO:CONTRASEÑA@HOST:5432/BASE
```

No escribas los datos a mano: en el **mapa de la app** (pestaña **Resumen**), abre **Cómo conectarse** en el addon de PostgreSQL y copia la URL. Solo te falta reemplazar `<PASSWORD>` por la contraseña que definiste en el addon.

En el código, lee siempre la variable. Por ejemplo, con `pg`:

```js
import pg from 'pg'

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL })
```

::: tip SSL
El addon no usa TLS. Si tu librería intenta conectarse con SSL y falla, desactívalo (por ejemplo, `?sslmode=disable` al final de la URL) o sigue [PostgreSQL con TLS](../extras/postgres-tls.md).
:::

## 2. Las migraciones al arrancar

La base del addon nace vacía y en Kubero nadie ejecuta las migraciones por ti. Haz que el contenedor las ejecute **antes** de iniciar el servidor. En `package.json`:

```json
{
  "scripts": {
    "migrate": "prisma migrate deploy",
    "start": "node dist/main.js",
    "start:prod": "npm run migrate && npm run start"
  }
}
```

Cambia `prisma migrate deploy` por el comando de tu herramienta (por ejemplo, `knex migrate:latest` o `node-pg-migrate up`). Todas ellas omiten las migraciones que ya se aplicaron, así que es seguro ejecutarlas en cada arranque.

## 3. Dockerfile

```dockerfile
FROM node:22-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

EXPOSE 3000
CMD ["npm", "run", "start:prod"]
```

Si usas Prisma, agrega `RUN npx prisma generate` antes de `npm run build` y no excluyas la carpeta `prisma/` en `.dockerignore`.

## 4. La app en Kubero

| Campo | Valor |
|---|---|
| Imagen | La que publica tu workflow de GitHub Actions |
| Puerto | El que escucha tu servidor (en el ejemplo, `3000`) |
| Variable `DATABASE_URL` | La URL copiada desde **Cómo conectarse** |

Tu servidor debe escuchar en `0.0.0.0`, no en `localhost`, o Kubernetes no podrá llegar a él.

## 5. Comprobar

Abre **Registros** de la app: deberías ver que se aplicaron las migraciones y que el servidor quedó escuchando. Si la app no arranca, sigue [Mi app no levanta](mi-app-no-levanta.md).

Cuando funcione con despliegues manuales, configura el [Autodeploy](../autodeploy.md).
