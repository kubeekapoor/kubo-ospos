# Kubo OSPOS: instalación local

Fork no oficial de [Open Source Point of Sale (OpenSourcePOS)](https://github.com/opensourcepos/opensourcepos)
preparado para ejecutarse localmente con Docker rootless.

- Versión base: OSPOS 3.4.4 (commit `8cf716421`).
- Estado de esta fase: instalación local operativa y persistente.
- **Datos reales prohibidos por ahora**: el disco no está cifrado y no existe
  un respaldo restaurable. Usa únicamente datos ficticios hasta completar la Fase 2.

Los archivos originales del repositorio (`Dockerfile`, `docker-compose.yml`,
`docker/docker-mysql.yml` y el código de la aplicación) no se modifican.
Todo lo propio de esta instalación vive en `kubo/`.

## Arquitectura

| Servicio | Imagen | Función | Puerto publicado |
|---|---|---|---|
| `app` | `kubo-ospos:3.4.4-local` | Apache 2.4 + PHP 8.4.29 + OSPOS | `127.0.0.1:8080` → `80` |
| `db` | `mariadb:11.4.14` fijada por `sha256` | Base de datos | Ninguno |

- Red privada `kubo-ospos_kubo-net`; solo `app` es accesible desde el host.
- La base de datos nunca se publica en el host.
- Los servicios usan `restart: unless-stopped` y registros rotados
  (`10 MB` por archivo, 5 archivos).

### Imágenes y herramientas fijadas

| Uso | Imagen o versión |
|---|---|
| Aplicación | `php:8.4.29-apache-trixie` |
| Construcción de recursos | `node:22.22-trixie-slim` |
| Dependencias PHP | `composer:2.11.4` |
| Base de datos | `mariadb:11.4.14` |

Todas las imágenes base están fijadas por etiqueta y huella `sha256` en
`Dockerfile` y `compose.yaml`.

## Archivos de `kubo/`

| Archivo | Uso |
|---|---|
| `Dockerfile` | Construcción multi-etapa: extensiones PHP, dependencias con Composer, recursos con Node/Gulp y etapa final limpia. |
| `Dockerfile.dockerignore` | Lista blanca: solo envía al constructor los archivos necesarios. Excluye `.env`, respaldos y datos locales. |
| `compose.yaml` | Servicios `app` y `db`, red, volúmenes y variables de entorno. |
| `php.ini` | Zona horaria PHP `America/Mazatlan`, `expose_php = Off`, errores ocultos al navegador y registrados. |
| `README.md` | Este manual. |

## Requisitos

- Docker Engine rootless y `docker compose` (plugin v2), sin `sudo`.
- El usuario ejecuta Docker sin pertenecer al grupo `docker`.
- `openssl` para generar contraseñas.
- Puertos libres en el host: `127.0.0.1:8080`. No se usa el puerto `3306`.

## Datos y secretos locales

Todo lo que no debe estar en el repositorio se guarda en:

```text
~/.local/share/kubo-ospos/
├── secrets.env            # variables de conexión y rutas (600)
└── config/
    └── .env               # claves generadas por OSPOS (640)
```

- `~/.local/share/kubo-ospos` debe tener permisos `700`.
- `config` debe tener permisos `711` para que `www-data` pueda leer `.env`.
- `secrets.env` no se monta dentro de los contenedores; Compose solo lee las
  variables que necesita.
- No borres `config/.env` ni lo regeneres: contiene `encryption.key` y
  `throttle.key`. Si se pierde, los secretos cifrados en la base dejan de leerse.
- No uses el archivo `docker/.env` versionado del proyecto original.

### Variables de `secrets.env`

| Variable | Obligatoria | Descripción |
|---|---|---|
| `KUBO_DB_NAME` | Sí | Nombre de la base de datos (por ejemplo `ospos`). |
| `KUBO_DB_USER` | Sí | Usuario de OSPOS en MariaDB. |
| `KUBO_DB_PASSWORD` | Sí | Contraseña de ese usuario. |
| `KUBO_DB_ROOT_PASSWORD` | Sí | Contraseña de root de MariaDB. |
| `KUBO_CONFIG_DIR` | Sí | Ruta absoluta a `~/.local/share/kubo-ospos/config`. |
| `KUBO_REVISION` | No | Commit que se anota en las etiquetas de la imagen. |

`compose.yaml` usa la sintaxis `${VARIABLE:?mensaje}`, así que Compose se
detiene si falta alguna variable obligatoria. No hay contraseñas escritas
en el repositorio.

Las contraseñas de MariaDB se aplican cuando se crea el volumen por primera
vez. Cambiarlas después en `secrets.env` no las cambia dentro de la base.

## Instalación desde cero

Ejecutar desde la raíz del repositorio (`kubo-ospos/`), no desde `kubo/`.
En cada terminal nueva vuelve a exportar `KUBO_STATE` y `KUBO_ENV`.

### 1. Preparar el entorno privado

```bash
cd ~/Proyectos/Kubo-Ospos/kubo-ospos

export KUBO_STATE="$HOME/.local/share/kubo-ospos"
export KUBO_ENV="$KUBO_STATE/secrets.env"

mkdir -p "$KUBO_STATE/config"
chmod 700 "$KUBO_STATE"
chmod 711 "$KUBO_STATE/config"
```

Comprueba si `secrets.env` ya existe antes de crearlo. Si no existe:

```bash
umask 077
{
    printf 'KUBO_DB_NAME=ospos\n'
    printf 'KUBO_DB_USER=ospos\n'
    printf 'KUBO_CONFIG_DIR=%s/config\n' "$KUBO_STATE"
    printf 'KUBO_DB_PASSWORD=%s\n' "$(openssl rand -hex 24)"
    printf 'KUBO_DB_ROOT_PASSWORD=%s\n' "$(openssl rand -hex 24)"
} > "$KUBO_ENV"
chmod 600 "$KUBO_ENV"
```

Si el archivo ya existe, no lo sobrescribas. Comprueba únicamente que las
variables estén definidas sin mostrar sus valores:

```bash
for key in KUBO_DB_NAME KUBO_DB_USER KUBO_DB_PASSWORD KUBO_DB_ROOT_PASSWORD KUBO_CONFIG_DIR; do
    if grep -q "^${key}=." "$KUBO_ENV"; then
        echo "$key: definida"
    else
        echo "$key: FALTA"
    fi
done
```

### 2. Construir la imagen

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml build app
```

La compilación falla si PHP no cumple los requisitos de `docs/INSTALL.md`
o si falta alguna extensión requerida.

### 3. Validar y arrancar MariaDB

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml config --quiet

docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml up -d --wait db
```

`config --quiet` no imprime nada si el archivo es válido. No uses
`config` sin `--quiet` salvo que quieras ver las contraseñas interpoladas.

Espera a que `db` aparezca como `healthy`:

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml ps
```

### 4. Generar las claves de OSPOS

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml run --rm --no-deps app \
  php spark env:provision
```

En una base recién creada el comando genera `encryption.key` y `throttle.key`,
las guarda en `config/.env` y después muestra un error al consultar una tabla
que todavía no existe. Es esperado y no hay que borrar el archivo ni
regenerar las claves. La salida confirma `throttle.key: present` y
`encryption.key: new CI4 key generated`.

Comprueba existencia y permisos sin leer el contenido:

```bash
if [ -s "$KUBO_STATE/config/.env" ]; then
    stat -c '%n permisos=%a propietario=%U:%G' "$KUBO_STATE/config/.env"
else
    echo "No se creó la configuración de OSPOS"
fi
```

Debe mostrarse el archivo con permisos `640` o más restrictivos.

### 5. Arrancar la aplicación

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml up -d --wait app
```

Comprueba el estado y la publicación de puertos:

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml ps
ss -ltn '( sport = :8080 or sport = :3306 )'
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/
```

Resultados esperados:

- `app` y `db` en ejecución; `db` en `healthy`.
- `ss` muestra únicamente `127.0.0.1:8080`.
- El puerto `3306` no aparece publicado.
- `curl` responde `302` hacia `http://127.0.0.1:8080/login`.
- En `docker compose ps`, la columna PORTS de `db` muestra `3306/tcp`, que es
  el puerto interno de la imagen y no una publicación en el host.

### 6. Inicializar OSPOS

Abre `http://127.0.0.1:8080` o `http://localhost:8080`.

1. En una base vacía aparece **Database Initialization Required**.
2. Pulsa **Initialize** y espera sin recargar ni cerrar la pestaña.
   La migración tarda varios minutos. Al terminar, el esquema tiene 39 tablas.
3. Entra con las credenciales iniciales documentadas:
   usuario `admin`, contraseña `pointofsale`.
4. Cambia la contraseña de `admin` de inmediato.
5. Ve a **Configuración → Localización**, elige `America/Mazatlan` y guarda.

No vuelvas a pulsar Initialize ni ejecutes migraciones manualmente, salvo
que OSPOS lo pida tras una actualización.

### 7. Comprobar la persistencia

Sin usar `-v`:

```bash
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml down
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml up -d --wait
```

Después de reiniciar, inicia sesión con la contraseña nueva y confirma que la
zona horaria sigue en `America/Mazatlan`.

## Ajustes importantes de `compose.yaml`

### `ALLOWED_HOSTNAMES`

```yaml
ALLOWED_HOSTNAMES: "127.0.0.1:8080,localhost:8080"
```

Debe incluir el puerto. OSPOS compara el valor completo de `Host` (que el
navegador envía como `127.0.0.1:8080` o `localhost:8080`) contra esta lista.
Si no coincide, usa el primer host como respaldo y pierde el puerto, redirigiendo
a `http://127.0.0.1/login` (puerto 80), donde no hay nada escuchando.
Si cambias el puerto publicado, actualiza ambas entradas.

### Otras variables de `app`

| Variable | Valor | Motivo |
|---|---|---|
| `CI_ENVIRONMENT` | `production` | Oculta errores al navegador. |
| `FORCE_HTTPS` | `false` | Tráfico solo local sin certificado. |
| `TZ` | `America/Mazatlan` | Zona horaria del sistema. |
| `OSPOS_ENV_DIR` | `/run/ospos-config` | Punto de montaje de la configuración. |
| `OSPOS_ENV_GROUP` | `www-data` | Grupo con lectura del `.env`. |
| `MYSQL_HOST_NAME` | `db` | Nombre del servicio de base de datos. |
| `MYSQL_DB_NAME`, `MYSQL_USERNAME`, `MYSQL_PASSWORD` | desde `secrets.env` | Conexión de OSPOS. |

La zona horaria se configura en tres lugares que deben coincidir en
`America/Mazatlan`: `TZ` en Compose, `date.timezone` en `kubo/php.ini` y la
opción de Localización dentro de OSPOS.

## Operación diaria

```bash
# Estado
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml ps

# Registros
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml logs --tail=80 app
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml logs --tail=80 db

# Parar y arrancar conservando datos
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml down
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml up -d --wait

# Reconstruir la imagen y aplicar cambios a app
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml build app
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml up -d --force-recreate --no-deps app

# Recrear solo app tras cambiar una variable (por ejemplo ALLOWED_HOSTNAMES)
docker compose --env-file "$KUBO_ENV" -f kubo/compose.yaml up -d --force-recreate --no-deps app
```

No uses `docker compose down -v`: elimina los volúmenes `db-data`, `uploads`
y `logs`. `down` sin `-v` conserva los datos.

## Volúmenes y persistencia

| Volumen | Contenido |
|---|---|
| `kubo-ospos_db-data` | Base de datos MariaDB completa. |
| `kubo-ospos_uploads` | Imágenes subidas en `/app/public/uploads`. |
| `kubo-ospos_logs` | Registros de OSPOS en `/app/writable/logs`. |
| Bind `KUBO_CONFIG_DIR` → `/run/ospos-config` | `.env` de OSPOS con sus claves. |

`create_host_path: false` hace que Compose falle si la carpeta de configuración
no existe, en lugar de crearla con permisos incorrectos.

El resto del código vive dentro de la imagen y no se modifica en caliente.
La base y las subidas sobreviven a `down` y a reconstrucciones de la imagen.

## Diagnóstico

- **`AH00558: apache2: Could not reliably determine the server's fully qualified domain name`**:
  advertencia inofensiva de Apache. No afecta a la aplicación.
- **`Database Initialization Required`**: normal en base vacía; pulsa Initialize.
- **La página no carga y `curl` devuelve `302` con `Location: http://127.0.0.1/login`**:
  falta el puerto en `ALLOWED_HOSTNAMES`. Corrígelo y recrea solo `app`.
- **`compose file ".../kubo/kubo/compose.yaml" is invalid`**:
  ejecutaste el comando desde `kubo/`. Vuelve a la raíz del repositorio.
- **`env:provision` falla en base vacía después de generar las claves**:
  comportamiento conocido; las claves ya están guardadas. Repetir el comando
  cuando exista el esquema debe responder que ya están presentes.
- **`www-data NO puede leer .env`**: repite `env:provision` para que ajuste el
  grupo; no cambies permisos a mano.
- **Comprobar si el navegador recibe la redirección correcta**:

```bash
curl -sS -D - -o /dev/null --max-time 5 http://127.0.0.1:8080/ | grep -i '^Location:'
```

Debe mostrar `Location: http://127.0.0.1:8080/login`.

Al revisar registros no pegues líneas con contraseñas, claves o rutas privadas.
Para ver la configuración sin imprimir secretos usa siempre `config --quiet`.

## Copias de seguridad: estado actual

**No hay respaldo automático ni restauración probada todavía.** Tampoco hay
cifrado de disco. Por eso la Fase 1 solo admite datos ficticios.

No se debe considerar segura ninguna venta real hasta completar la Fase 2:
cifrado del disco, respaldo local cifrado y ensayo de restauración.

## Fuera de alcance de esta fase

- Cifrado de disco y respaldos cifrados restaurables (Fase 2).
- Configuración del negocio: empresa, moneda, impuestos, métodos de pago.
- Pago con tarjeta manual, escáner, impresora de tickets e impresora carta (Fase 3).
- Actualizaciones de OSPOS, dependencias e imágenes (Fase 4).
- Cambios al código de la aplicación o al `Dockerfile` original.

## Licencia y atribución

Este proyecto conserva `LICENSE` y la atribución a OpenSourcePOS (autoría
original de jekkos, objecttothis y colaboradores). Kubo OSPOS es un fork no
oficial y no está avalado por el proyecto original.
