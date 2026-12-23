# restic-bindmounts-compose

Idiomas: [English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Esperanto](README.eo.md)

Plantilla minimalista y resiliente de Docker Compose para respaldar automáticamente carpetas del host (*bind mounts*) en modo de solo lectura hacia un almacenamiento compatible con S3 (como Garage o MinIO) usando [restic](https://github.com/restic/restic).

## Características

- Sin imagen personalizada que mantener: usa `alpine:latest` y el paquete oficial `restic`.
- Arranque resiliente: si la red o el servidor S3 aún no están disponibles tras reiniciar el host, el contenedor no entra en bucle de fallos (`crond` arranca con normalidad y la copia se pospone al siguiente ciclo).
- Copias cifradas, incrementales y deduplicadas en solo lectura (`:ro`).
- Política de retención automática (`--keep-daily`, `--keep-weekly`, `--keep-monthly`).

## Requisitos previos

- Docker y Docker Compose
- Un repositorio compatible con S3 accesible por red local o mediante un túnel cifrado (p. ej. Garage, MinIO)

## Instalación

1. Copiar `.env.example` a `.env` y completar con los valores reales:

```bash
cp .env.example .env
chmod 600 .env
```

2. Ajustar la sección `volumes:` en `compose.yaml` con las carpetas del host que se desean respaldar (siempre con `:ro`).

3. Iniciar el contenedor:

```bash
docker compose up -d
```

4. Inicializar el repositorio restic una sola vez (si aún no existe):

```bash
docker exec restic-bindmounts restic init
```

5. Ejecutar una primera copia manual para comprobar que todo funciona:

```bash
docker exec restic-bindmounts restic backup /data --tag bindmounts --host "$RESTIC_HOST" --exclude "*.log"
docker exec restic-bindmounts restic snapshots
```

## Restauración

Listar los snapshots disponibles:

```bash
docker exec restic-bindmounts restic snapshots
```

Restaurar un snapshot en un directorio temporal:

```bash
docker exec restic-bindmounts restic restore latest --target /tmp/restore
```

Para restaurar directamente en el host, monte temporalmente una carpeta de destino en `compose.yaml` o ejecute `restic` desde el host con el mismo archivo `.env`.

## Notas de seguridad

- No subir nunca al repositorio el archivo `.env` con `RESTIC_PASSWORD` ni las credenciales S3.
- Guardar una copia de `RESTIC_PASSWORD` fuera del servidor respaldado: sin ella, los snapshots no se pueden recuperar.
- Priorizar HTTPS o una red privada aislada para acceder al almacenamiento S3.
