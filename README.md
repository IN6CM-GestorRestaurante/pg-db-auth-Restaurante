# PostgreSQL con Docker Compose

Guía paso a paso para levantar la base de datos PostgreSQL definida en `docker-compose.yml` dentro de esta carpeta.

## Stack y prerequisitos

- Docker Engine 20.10+ y Docker Compose v2, o `docker compose` integrado.
- Verifica la instalación con `docker --version` y `docker compose version`.
- Puerto disponible en el host: `5435`, mapeado al `5432` del contenedor.
- Permisos para crear volúmenes locales. Este proyecto usa el volumen nombrado `postgres_data`.

## Variables importantes

- Imagen: `postgres:13`
- Contenedor: `in6am_postgres`
- Base de datos: `kinal_sports`
- Usuario: `IN6AM`
- Password: `In6amKnl!`
- Puerto host: `5435`

## Estructura del proyecto

- `docker-compose.yml`: define el servicio PostgreSQL.
- `README.md`: instrucciones para levantar, detener y respaldar la base.

## Pasos para levantar el contenedor

1. Ubícate en esta carpeta, la que contiene `docker-compose.yml`.
2. Levanta el servicio en segundo plano:

```bash
docker compose up -d
```

3. Verifica que el contenedor está arriba:

```bash
docker ps --filter "name=in6am_postgres"
```

4. Prueba la conexión local, si tienes `psql` instalado:

```bash
psql -h localhost -p 5435 -U IN6AM -d kinal_sports
```

Si te conectas desde otro contenedor, el host suele ser `host.docker.internal`:

```bash
psql -h host.docker.internal -p 5435 -U IN6AM -d kinal_sports
```

Cuando pida contraseña, usa `In6amKnl!`.

## Operaciones comunes

- Detener contenedor:

```bash
docker compose stop
```

- Detener y eliminar contenedor, manteniendo el volumen de datos:

```bash
docker compose down
```

- Detener, eliminar y borrar volúmenes. Esto destruye los datos:

```bash
docker compose down -v
```

- Ver logs en vivo:

```bash
docker compose logs -f postgres
```

## Errores frecuentes y soluciones

- `port is already allocated`: otro proceso usa el puerto `5435`. Cambia el mapeo en `docker-compose.yml` y vuelve a levantar.
- `permission denied` al crear volumen o escribir datos: ejecuta Docker con un usuario que tenga permisos adecuados.
- Credenciales incorrectas: revisa `POSTGRES_USER`, `POSTGRES_PASSWORD` y `POSTGRES_DB` en el compose, luego recrea la instancia con `docker compose down -v && docker compose up -d`.
- Conexiones rechazadas desde el cliente local: confirma que el contenedor está corriendo con `docker ps` y que el firewall permite el puerto `5435`.

## Limpieza y respaldo

- Respaldar la base desde el host:

```bash
pg_dump -h localhost -p 5435 -U IN6AM -d kinal_sports > backup.sql
```

- Restaurar la base desde un respaldo:

```bash
psql -h localhost -p 5435 -U IN6AM -d kinal_sports < backup.sql
```

- Borrar datos por completo:

```bash
docker compose down -v
```

## Notas

- El volumen `postgres_data` preserva los datos entre reinicios.
- Si cambias usuario, contraseña o base de datos, recrea el contenedor con `docker compose down -v` antes de `up -d` para evitar inconsistencias.