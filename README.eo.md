# restic-bindmounts-compose

Lingvoj: [English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Esperanto](README.eo.md)

Minimuma kaj rezistema ŝablono de Docker Compose por aŭtomate sekurkopii dosierujojn de la gastiganto (*bind mounts*) nurlege al S3-kongrua stokado (ekzemple Garage aŭ MinIO) per [restic](https://github.com/restic/restic).

## Trajtoj

- Neniu propra bildo por prizorgi: uzas nur `alpine:latest` kaj la oficialan pakaĵon `restic`.
- Rezistema lanĉo: se la reto aŭ la S3-servilo ankoraŭ ne pretas post restarto, la ujo ne eniras ripetan paneon (`crond` lanĉiĝas normale kaj la sekurkopio simple prokrastiĝas ĝis la sekva fojo).
- Ĉifritaj, inkrementaj kaj deduplikitaj nurlegaj (`:ro`) sekurkopioj.
- Aŭtomata konservpolitiko (`--keep-daily`, `--keep-weekly`, `--keep-monthly`).

## Antaŭkondiĉoj

- Docker kaj Docker Compose
- S3-kongrua deponejo atingebla per loka reto aŭ ĉifrita tunelo (ekz. Garage, MinIO)

## Instalado

1. Kopii `.env.example` al `.env` kaj plenigi la realajn valorojn:

```bash
cp .env.example .env
chmod 600 .env
```

2. Adapti la sekcion `volumes:` en `compose.yaml` per la gastigantaj dosierujoj sekurkopiotaj (ĉiam kun `:ro`).

3. Lanĉi la ujon:

```bash
docker compose up -d
```

4. Pravalorizi la restic-deponejon unufoje (se ĝi ankoraŭ ne ekzistas):

```bash
docker exec restic-bindmounts restic init
```

5. Lanĉi unuan manan sekurkopion por kontroli ke ĉio funkcias:

```bash
docker exec restic-bindmounts restic backup /data --tag bindmounts --host "$RESTIC_HOST" --exclude "*.log"
docker exec restic-bindmounts restic snapshots
```

## Restarigo

Listigi disponeblajn momentfotojn (*snapshots*):

```bash
docker exec restic-bindmounts restic snapshots
```

Restarigi momentfoton en provizoran dosierujon:

```bash
docker exec restic-bindmounts restic restore latest --target /tmp/restore
```

Por restarigi rekte al la gastiganto, provizore muntu celan dosierujon en `compose.yaml` aŭ rulu `restic` rekte sur la gastiganto kun la sama `.env`-dosiero.

## Sekurecaj notoj

- Neniam enmetu la dosieron `.env` kun `RESTIC_PASSWORD` kaj S3-ŝlosiloj en Git.
- Konservu kopion de `RESTIC_PASSWORD` ekster la sekurkopiita servilo: sen ĝi, la momentfotoj estas neripareble perditaj.
- Preferu HTTPS aŭ izolitan privatan reton por aliri la S3-deponejon.
