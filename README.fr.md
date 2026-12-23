# restic-bindmounts-compose

Langues : [English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [Esperanto](README.eo.md)

Modèle Docker Compose minimaliste et résilient pour sauvegarder automatiquement des dossiers hôtes (*bind mounts*) en lecture seule vers un stockage S3 compatible (ex. Garage, MinIO) avec [restic](https://github.com/restic/restic).

## Caractéristiques

- Aucune image personnalisée à maintenir : repose uniquement sur `alpine:latest` et le paquet officiel `restic`.
- Démarrage résilient : si le réseau ou le serveur S3 n'est pas encore prêt après un redémarrage de l'hôte, le conteneur ne passe pas en boucle de plantage (`crond` démarre normalement et la sauvegarde est simplement reportée au cycle suivant).
- Sauvegarde chiffrée, incrémentale et dédupliquée en lecture seule (`:ro`).
- Politique de rétention automatique (`--keep-daily`, `--keep-weekly`, `--keep-monthly`).

## Prérequis

- Docker et Docker Compose
- Un dépôt S3 compatible accessible sur le réseau local ou via un tunnel chiffré (ex. Garage, MinIO)

## Mise en place

1. Copier `.env.example` vers `.env` et renseigner vos valeurs réelles :

```bash
cp .env.example .env
chmod 600 .env
```

2. Adapter la section `volumes:` dans `compose.yaml` avec les dossiers hôtes à sauvegarder (toujours en `:ro`).

3. Démarrer le conteneur :

```bash
docker compose up -d
```

4. Initialiser le dépôt restic une seule fois (si ce n'est pas déjà fait) :

```bash
docker exec restic-bindmounts restic init
```

5. Lancer une première sauvegarde manuelle pour vérifier que tout fonctionne :

```bash
docker exec restic-bindmounts restic backup /data --tag bindmounts --host "$RESTIC_HOST" --exclude "*.log"
docker exec restic-bindmounts restic snapshots
```

## Restauration

Lister les snapshots disponibles :

```bash
docker exec restic-bindmounts restic snapshots
```

Restaurer un snapshot dans un dossier temporaire :

```bash
docker exec restic-bindmounts restic restore latest --target /tmp/restore
```

Pour restaurer vers l'hôte, montez temporairement un dossier de destination dans `compose.yaml` ou utilisez `restic` directement depuis la machine hôte avec le même fichier `.env`.

## Notes de sécurité

- Ne jamais commiter le fichier `.env` contenant `RESTIC_PASSWORD` et les clés S3.
- Conserver une copie du mot de passe `RESTIC_PASSWORD` hors du serveur sauvegardé : sans lui, les snapshots sont irrécupérables.
- Privilégier HTTPS ou un réseau privé isolé pour l'accès au dépôt S3.
