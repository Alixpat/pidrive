# pidrive

Raspberry Pi 3B serveur de fichiers — stockage domestique accessible en SFTP, en local sur le LAN et à distance via Tailscale, avec sauvegarde chiffrée vers Google Cloud Storage.

## Matériel

| Composant | Détail |
|---|---|
| Board | Raspberry Pi 3 Model B Rev 1.2 (1 Go RAM) |
| Stockage système | Carte SD 16 Go |
| Stockage données | WD PiDrive 1 To (USB, ext4) |
| Réseau | Ethernet (recommandé) + WiFi |

## Installation de base

### 1. Flasher la carte SD

Depuis une machine Debian 13 (Trixie), installer rpi-imager (paquet absent des dépôts) :

```bash
wget https://downloads.raspberrypi.org/imager/imager_latest_amd64.deb
sudo apt install ./imager_latest_amd64.deb
sudo rpi-imager
```

**Écran de sélection :**

1. **Modèle** : `Raspberry Pi 3`
2. **OS** : `Raspberry Pi OS (other)` → `Raspberry Pi OS Lite (64-bit)` (Trixie)
3. **Stockage** : sélectionner la carte SD

**Personnalisation OS** : configurer hostname (`pidrive`), utilisateur, WiFi, timezone (`Europe/Paris`), clavier (`fr`), et activer SSH par clé publique.

### 2. Premier boot

Insérer la SD dans le Pi, brancher l'Ethernet et le PiDrive en USB, alimenter.

```bash
ssh <user>@pidrive.local
```

### 3. Mise à jour

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

### 4. Monter le PiDrive

Le PiDrive est un disque USB ext4 déjà formaté et contenant des données. L'UUID du filesystem ne change pas lors de la réinstallation du système.

```bash
# Vérifier que le disque est détecté
lsblk -f
```

> Le PiDrive doit apparaître comme `sda1` avec le type `ext4`. Noter l'UUID affiché, il sera utilisé dans le fstab.

```bash
# Créer le point de montage
sudo mkdir -p /media/pidrive

# Récupérer l'UUID du PiDrive
UUID=$(lsblk -no UUID /dev/sda1)

# Ajouter au fstab (montage par UUID, plus fiable que PARTUUID pour un disque USB)
echo "UUID=${UUID} /media/pidrive ext4 defaults,auto,users,rw,nofail 0 0" | sudo tee -a /etc/fstab

# Recharger la config fstab dans systemd puis monter
sudo systemctl daemon-reload
sudo mount -a

# Vérifier
df -h /media/pidrive
ls /media/pidrive
```

> L'option `nofail` permet au Pi de démarrer même si le disque USB est absent. Sans cette option, un disque déconnecté bloque le boot.

### 5. IP statique (optionnel)

Vérifier le nom de la connexion :

```bash
nmcli con show
```

```bash
sudo nmcli con mod "netplan-eth0" \
  ipv4.addresses <IP>/24 \
  ipv4.gateway <GATEWAY> \
  ipv4.dns "<DNS1> <DNS2>" \
  ipv4.method manual

sudo nmcli con up "netplan-eth0"
```

---

## Tailscale — accès distant sécurisé

Tailscale crée un VPN mesh basé sur WireGuard. Le Pi n'a pas besoin d'IP publique ni de NAT entrant — la connexion sortante vers les serveurs de coordination Tailscale suffit. Le trafic entre appareils est chiffré point-à-point.

### Installation

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Un lien d'authentification s'affiche. L'ouvrir dans un navigateur et se connecter (GitHub, Google, email).

### Vérification

```bash
# IP Tailscale du Pi (en 100.x.x.x)
tailscale ip -4

# Appareils connectés au tailnet
tailscale status
```

> Installer Tailscale sur tous les appareils qui doivent accéder au PiDrive (PC, téléphone, tablette). L'accès SFTP fonctionne via l'IP Tailscale depuis n'importe où, comme si les appareils étaient sur le même réseau local.

---

## Accès SFTP

L'accès aux fichiers se fait via SFTP, fourni nativement par le serveur SSH — aucun service supplémentaire à installer. Deux modes d'accès :

- **LAN** : connexion directe via l'IP locale du Pi, débit maximal (limité par l'Ethernet 100 Mbps du Pi 3B)
- **Tailscale** : connexion via l'IP Tailscale (100.x.x.x), depuis n'importe où dans le monde

### Nautilus (GNOME Files)

Configurer deux favoris dans Nautilus pour accéder au PiDrive selon le contexte :

**Favori LAN** (réseau local, débit maximal) :

`Fichiers → Autres emplacements → Se connecter au serveur` :

```
sftp://<user>@<IP_LAN>/media/pidrive
```

**Favori Tailscale** (accès distant, depuis n'importe où) :

```
sftp://<user>@<IP_TAILSCALE>/media/pidrive
```

> Remplacer `<IP_LAN>` par l'IP locale du Pi (ex. `192.168.1.x`) et `<IP_TAILSCALE>` par l'IP Tailscale (ex. `100.x.x.x`, visible via `tailscale ip -4`).

Après connexion, clic droit sur le dossier dans la barre latérale → **Ajouter un favori**. Renommer en `PiDrive (LAN)` et `PiDrive (Tailscale)`.

> Le favori LAN est à privilégier en local — la connexion passe directement par l'Ethernet sans transit Tailscale. Le favori Tailscale est pour l'accès à distance.

### Android

Installer Tailscale depuis le Play Store. Utiliser un gestionnaire de fichiers compatible SFTP (Solid Explorer, Material Files, Total Commander + plugin SFTP) avec :

- **Hôte** : `<IP_TAILSCALE>` ou `pidrive`
- **Port** : 22
- **Chemin** : `/media/pidrive`
- **Auth** : clé SSH ou mot de passe

---

## Synchronisation LAN (rsync)

rsync permet de synchroniser des fichiers entre machines du réseau via SSH. Installer rsync si nécessaire :

```bash
sudo apt install rsync
```

### Pousser un répertoire local vers le PiDrive

Certains répertoires locaux peuvent contenir des fichiers appartenant à root (chroots, conteneurs Docker, environnements de build). Pour que rsync puisse tout lire, il faut le lancer avec `sudo`. L'option `-e "ssh -i ..."` force l'utilisation de la clé SSH de l'utilisateur courant (sinon sudo chercherait celle de root).

Les options `--no-owner --no-group` font que tous les fichiers arrivent sur le PiDrive en tant que l'utilisateur SSH de destination (ex. `pi:pi`), quel que soit leur propriétaire d'origine. Le contenu et les permissions (`rwxr-xr-x`) sont conservés, seuls propriétaire et groupe sont remplacés.

```bash
sudo rsync -avz --delete --no-owner --no-group \
  -e "ssh -i /home/<user>/.ssh/<clé>" \
  ~/Documents/ \
  <user>@<IP_LAN>:/media/pidrive/documents/
```

> Remplacer `/home/<user>/.ssh/<clé>` par le chemin de la clé SSH (ex. `id_ed25519`).

Quelques variantes :

```bash
# Pousser sans --delete (ne supprime rien sur le PiDrive, accumulation)
sudo rsync -avz --no-owner --no-group \
  -e "ssh -i /home/<user>/.ssh/<clé>" \
  ~/Photos/ \
  <user>@<IP_LAN>:/media/pidrive/photos/

# Pousser plusieurs répertoires d'un coup
sudo rsync -avz --delete --no-owner --no-group \
  -e "ssh -i /home/<user>/.ssh/<clé>" \
  ~/Documents/ \
  ~/Photos/ \
  ~/Projets/ \
  <user>@<IP_LAN>:/media/pidrive/
```

> Attention au sens de `--delete` : ici, c'est le PiDrive (destination) qui perd les fichiers absents de la source locale. S'assurer que le PC contient bien la version de référence avant de lancer avec `--delete`.

Pour un dry-run (simuler sans rien modifier) :

```bash
sudo rsync -avzn --delete --no-owner --no-group \
  -e "ssh -i /home/<user>/.ssh/<clé>" \
  ~/Documents/ \
  <user>@<IP_LAN>:/media/pidrive/documents/
```

> L'option `-n` (ou `--dry-run`) affiche ce qui serait transféré ou supprimé sans rien exécuter.

#### Autoriser sudo sans mot de passe pour rsync

Nécessaire pour l'automatisation par cron (pas de prompt interactif) :

```bash
sudo visudo -f /etc/sudoers.d/rsync-pidrive
```

Ajouter :

```
<user> ALL=(root) NOPASSWD: /usr/bin/rsync
```

> Cela autorise uniquement la commande `rsync` en sudo sans mot de passe, pas un accès root complet.

#### Automatisation (cron côté PC)

Créer un script de synchronisation :

```bash
export RSYNC_USER=<user>
export RSYNC_HOST=<IP_LAN>
export RSYNC_SSH_KEY=/home/<user>/.ssh/<clé>
export RSYNC_TAG=rsync-to-pidrive

mkdir -p ~/.local/bin
tee ~/.local/bin/rsync-to-pidrive.sh << SCRIPT
#!/bin/bash
TAG="${RSYNC_TAG}"
logger -t \$TAG "Début de la synchronisation vers le PiDrive"
sudo rsync -az --delete --no-owner --no-group \
  -e "ssh -i ${RSYNC_SSH_KEY}" \
  ~/Documents/ \
  ~/Photos/ \
  ~/Projets/ \
  ${RSYNC_USER}@${RSYNC_HOST}:/media/pidrive/ 2>&1 | logger -t \$TAG
if [ \${PIPESTATUS[0]} -eq 0 ]; then
  logger -t \$TAG "Synchronisation terminée avec succès"
else
  logger -t \$TAG "ERREUR : synchronisation échouée (code \${PIPESTATUS[0]})"
fi
SCRIPT
chmod +x ~/.local/bin/rsync-to-pidrive.sh
```

> Adapter les répertoires source (`~/Documents/`, `~/Photos/`, `~/Projets/`) selon le besoin.

```bash
crontab -e
```

Ajouter :

```
0 2 * * 0,2-6 /home/<user>/.local/bin/rsync-to-pidrive.sh
```

> Planifié à 02h00 tous les jours sauf le lundi (`0,2-6` = dimanche, mardi à samedi). Le lundi à 02h00 est réservé à la sauvegarde du PiDrive vers un autre PC.

Consulter les logs :

```bash
sudo journalctl -t rsync-to-pidrive
```

### Sauvegarder le PiDrive vers un PC du LAN

Copie miroir de l'intégralité du PiDrive sur un autre ordinateur du réseau, pour une restauration rapide sans dépendre d'Internet.

```
PiDrive ──rsync over SSH──→ PC / serveur du LAN
```

Créer le répertoire de destination (même chemin que sur le Pi) :

```bash
sudo mkdir -p /media/pidrive
sudo chown $USER:$USER /media/pidrive
```

Lancer la synchronisation **depuis le PC** qui reçoit la copie :

```bash
rsync -avz --delete \
  <user>@<IP_LAN>:/media/pidrive/ \
  /media/pidrive/
```

> Le `/` final sur le chemin source est important : `/media/pidrive/` copie le **contenu** du dossier. Sans le slash, rsync créerait `/media/pidrive/pidrive/`.

Options :

- `-a` : mode archive (permissions, dates, liens symboliques)
- `-v` : verbeux
- `-z` : compression pendant le transfert
- `--delete` : supprime côté destination les fichiers qui n'existent plus sur le PiDrive (miroir exact). Retirer cette option pour garder un historique cumulatif.

> Avec `--delete`, la destination est un miroir strict du PiDrive. Sans `--delete`, les fichiers supprimés sur le PiDrive restent dans la copie locale — utile comme filet de sécurité, mais l'espace utilisé augmente avec le temps.

### Automatisation (cron côté PC)

Créer un script de synchronisation :

```bash
export RSYNC_USER=<user>
export RSYNC_HOST=<IP_LAN>
export RSYNC_SRC=/media/pidrive/
export RSYNC_DST=/media/pidrive/
export RSYNC_TAG=rsync-pidrive

mkdir -p ~/.local/bin
tee ~/.local/bin/rsync-pidrive.sh << SCRIPT
#!/bin/bash
TAG="${RSYNC_TAG}"
logger -t \$TAG "Début de la synchronisation"
rsync -az --delete ${RSYNC_USER}@${RSYNC_HOST}:${RSYNC_SRC} ${RSYNC_DST} 2>&1 | logger -t \$TAG
if [ \${PIPESTATUS[0]} -eq 0 ]; then
  logger -t \$TAG "Synchronisation terminée avec succès"
else
  logger -t \$TAG "ERREUR : synchronisation échouée (code \${PIPESTATUS[0]})"
fi
SCRIPT
chmod +x ~/.local/bin/rsync-pidrive.sh
```

> `PIPESTATUS[0]` récupère le code retour de rsync (et non celui de la commande suivante dans le pipe).

Planifier l'exécution :

```bash
crontab -e
```

Ajouter :

```
0 2 * * 1 /home/<user>/.local/bin/rsync-pidrive.sh
```

Décomposition :

- `0 2 * * 1` → tous les lundis à 02h00 (minute 0, heure 2, tous les jours du mois, tous les mois, lundi)

Consulter les logs :

```bash
sudo journalctl -t rsync-pidrive
```

> L'authentification par clé SSH est nécessaire pour l'automatisation. Copier la clé publique sur le Pi : `ssh-copy-id <user>@<IP_LAN>`.

---

## Sauvegarde chiffrée vers Google Cloud Storage (restic)

> **⚠️ Cette section n'a pas encore été mise en œuvre ni testée.** La procédure ci-dessous est documentée à titre de référence pour une implémentation future. Les commandes, la configuration et la politique de rétention devront être validées avant toute mise en production.

restic effectue des sauvegardes incrémentales par déduplication de blocs. Seuls les blocs modifiés sont envoyés. Toutes les données sont chiffrées côté client (AES-256) avant l'envoi — Google ne voit que des blobs opaques.

Seuls les répertoires importants sont sauvegardés (pas l'intégralité du disque).

```
Répertoires sélectionnés → restic (chiffrement + déduplication) → GCS bucket
```

### Fonctionnement de restic

restic découpe chaque fichier en blocs de taille variable (content-defined chunking). À chaque backup, il compare les blocs avec ceux déjà présents dans le repository :

- **Bloc identique** → pas de transfert (déjà stocké)
- **Bloc modifié ou nouveau** → chiffré puis envoyé

Chaque backup crée un **snapshot** : un instantané complet de l'arborescence à un instant T. Mais en termes de stockage, seuls les blocs uniques existent. Dix snapshots d'un fichier inchangé ne consomment l'espace que d'un seul exemplaire.

Le **chiffrement** est appliqué avant tout envoi. Chaque blob est chiffré en AES-256-CTR avec un MAC Poly1305. La clé dérive du mot de passe du repository via scrypt. Sans ce mot de passe, les données dans le bucket GCS sont illisibles.

### Prérequis GCS

1. Se connecter à la [Google Cloud Console](https://console.cloud.google.com/)
2. Sélectionner un projet existant (ou en créer un)
3. Activer l'API **Cloud Storage** (menu API & Services → Bibliothèque)
4. Créer un bucket :
   - Nom : un nom unique (ex. `pidrive-backup-xxx`)
   - Région : `europe-west1` (ou la région la plus proche)
   - Classe : laisser la classe par défaut
5. Créer un **Service Account** (menu IAM → Comptes de service) :
   - Nom : `restic-backup`
   - Rôle : `Storage Object Admin` (limité au bucket)
6. Créer une clé JSON pour ce service account et la télécharger

> Le coût est négligeable pour quelques Go : ~$0.023/Go/mois en classe Standard, soit moins de 0.25€/mois pour 10 Go. Pas de frais de retrieval ni de rétention minimum.

### Installation de restic

```bash
sudo apt update && sudo apt install -y restic
```

> restic est dans les dépôts Debian 13. Vérifier la version : `restic version`. Si une version plus récente est nécessaire, télécharger le binaire ARM64 depuis les [releases GitHub](https://github.com/restic/restic/releases).

### Configuration

```bash
# Créer un répertoire de configuration
sudo mkdir -p /etc/restic
sudo chmod 700 /etc/restic

# Copier la clé JSON du service account
sudo cp /chemin/vers/gcs-key.json /etc/restic/gcs-key.json
sudo chmod 600 /etc/restic/gcs-key.json

# Stocker le mot de passe du repository restic
# IMPORTANT : noter ce mot de passe en lieu sûr, sa perte = données irrécupérables
echo 'MOT_DE_PASSE_FORT' | sudo tee /etc/restic/password
sudo chmod 600 /etc/restic/password

# Variables d'environnement
sudo tee /etc/restic/env << 'EOF'
export GOOGLE_PROJECT_ID=mon-projet-gcp
export GOOGLE_APPLICATION_CREDENTIALS=/etc/restic/gcs-key.json
export RESTIC_REPOSITORY=gs:pidrive-backup:/
export RESTIC_PASSWORD_FILE=/etc/restic/password
EOF
sudo chmod 600 /etc/restic/env
```

> Remplacer `mon-projet-gcp` par l'ID du projet GCP et `pidrive-backup` par le nom du bucket créé.

### Définir les répertoires à sauvegarder

Créer la liste des chemins à inclure :

```bash
sudo tee /etc/restic/includes.txt << 'EOF'
/media/pidrive/documents
/media/pidrive/photos
/media/pidrive/projets
EOF
sudo chmod 600 /etc/restic/includes.txt
```

> Adapter les chemins aux répertoires réels du PiDrive. Un chemin par ligne.

Optionnel — exclure certains fichiers/dossiers :

```bash
sudo tee /etc/restic/excludes.txt << 'EOF'
lost+found
.Trash-*
*.tmp
*.cache
EOF
sudo chmod 600 /etc/restic/excludes.txt
```

### Initialiser le repository

```bash
source /etc/restic/env
restic init
```

> Ne le faire qu'une seule fois. restic crée sa structure (config, clés, index) dans le bucket.

### Premier backup

```bash
source /etc/restic/env
restic backup \
  --files-from /etc/restic/includes.txt \
  --exclude-file /etc/restic/excludes.txt \
  --verbose
```

> Pour quelques Go, le premier backup devrait passer en quelques minutes à quelques heures selon la bande passante. En cas d'interruption, relancer la même commande — restic reprend là où il s'est arrêté.

### Backups suivants (incrémentaux)

Strictement la même commande. restic compare les blocs avec le snapshot précédent et n'envoie que les différences :

```bash
source /etc/restic/env
restic backup \
  --files-from /etc/restic/includes.txt \
  --exclude-file /etc/restic/excludes.txt \
  --verbose
```

### Politique de rétention — snapshots et purge

**Un snapshot est une photo de tes dossiers à un instant T.** Si le backup tourne tous les jours, au bout d'un mois tu as 30 snapshots. Chacun permet de restaurer tes fichiers tels qu'ils étaient ce jour-là. C'est un historique : si tu supprimes un fichier par erreur mercredi, tu peux le récupérer dans le snapshot de mardi.

**La purge ne touche jamais tes fichiers actuels.** Le dernier snapshot contient toujours l'état complet de tous tes répertoires. La purge supprime uniquement les vieux snapshots intermédiaires dont tu n'as plus besoin pour remonter dans le temps. Les données de tes fichiers actuels restent intactes dans le bucket.

**Exemple concret.** Si on est le 14 mars 2026, avec la politique ci-dessous tu peux restaurer tes fichiers tels qu'ils étaient :

- Hier, avant-hier, etc. → les 7 derniers jours (un snapshot par jour)
- Fin février, mi-février, etc. → les 4 dernières semaines (un snapshot par semaine)
- Fin janvier, fin décembre, etc. → les 6 derniers mois (un snapshot par mois)
- Mars 2025, mars 2024 → les 2 dernières années (un snapshot par an)

Ce qui est purgé : par exemple le snapshot du 22 janvier. Tu as déjà celui de fin janvier pour ce mois-là, le 22 n'apporte rien de plus. Si des blocs de données n'étaient référencés que par ce snapshot du 22, `--prune` les supprime du bucket.

```bash
source /etc/restic/env
restic forget \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly 6 \
  --keep-yearly 2 \
  --group-by host \
  --prune
```

> `--group-by host` est important : par défaut, restic groupe les snapshots par chemins identiques. Si tu ajoutes ou retires un répertoire dans `includes.txt`, les nouveaux snapshots auraient des chemins différents et seraient traités comme une série séparée. Avec `--group-by host`, tous les snapshots du Pi sont dans le même groupe, quelle que soit l'évolution de la liste des répertoires.

### Ajouter ou retirer des répertoires

restic déduplique au niveau des **blocs**, pas des répertoires. Ajouter un nouveau répertoire n'entraîne pas un backup complet — seuls les blocs du nouveau répertoire sont envoyés. Tout ce qui était déjà sauvegardé reste intact, aucun re-upload.

```bash
# Ajouter un répertoire
echo '/media/pidrive/musique' | sudo tee -a /etc/restic/includes.txt

# Le prochain backup n'envoie que les blocs de /musique
sudo systemctl start restic-backup.service
```

De même, retirer un répertoire de `includes.txt` ne supprime pas ses données du bucket. Elles restent accessibles dans les anciens snapshots jusqu'à ce que la politique de rétention les purge naturellement.

### Automatisation (systemd timer)

Créer le service :

```bash
sudo tee /etc/systemd/system/restic-backup.service << 'EOF'
[Unit]
Description=restic backup vers GCS
After=network-online.target media-pidrive.mount
Wants=network-online.target
Requires=media-pidrive.mount

[Service]
Type=oneshot
EnvironmentFile=/etc/restic/env
ExecStart=/usr/bin/restic backup --files-from /etc/restic/includes.txt --exclude-file /etc/restic/excludes.txt --quiet
ExecStartPost=/usr/bin/restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --keep-yearly 2 --group-by host --prune
Nice=19
IOSchedulingClass=idle
EOF
```

> `Nice=19` et `IOSchedulingClass=idle` donnent la priorité la plus basse au backup pour ne pas impacter les transferts SFTP.

Créer le timer :

```bash
sudo tee /etc/systemd/system/restic-backup.timer << 'EOF'
[Unit]
Description=Backup quotidien vers GCS

[Timer]
OnCalendar=*-*-* 03:00:00
RandomizedDelaySec=1800
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now restic-backup.timer
```

> `Persistent=true` garantit que le backup s'exécute au prochain démarrage si le Pi était éteint à 03h00.

### Vérification et restauration

```bash
source /etc/restic/env

# Lister les snapshots
restic snapshots

# Voir le contenu d'un snapshot
restic ls latest
restic ls latest /media/pidrive/documents

# Comparer deux snapshots (fichiers ajoutés/modifiés/supprimés)
restic diff <ID_SNAPSHOT_1> <ID_SNAPSHOT_2>

# Vérifier l'intégrité du repository (métadonnées)
restic check

# Vérifier l'intégrité des données (plus long, lit les blobs dans GCS)
restic check --read-data-subset=10%
```

### Scénarios de restauration

**Fichier supprimé par erreur** :

```bash
source /etc/restic/env

# Chercher le fichier dans tous les snapshots
restic find fichier-important.pdf

# Restaurer depuis le snapshot qui le contient
restic restore <ID_SNAPSHOT> \
  --target /tmp/restore \
  --include /media/pidrive/documents/fichier-important.pdf

# Remettre en place
cp /tmp/restore/media/pidrive/documents/fichier-important.pdf /media/pidrive/documents/
```

**Corruption ou perte du PiDrive** — restauration complète sur un nouveau disque :

```bash
source /etc/restic/env

# Monter le nouveau disque sur /media/pidrive
# (suivre la procédure de montage en section 4)

# Restaurer le dernier snapshot
restic restore latest --target /
```

**Explorer les anciennes versions** — naviguer dans les snapshots comme un système de fichiers :

```bash
source /etc/restic/env
sudo apt install -y fuse
mkdir -p /tmp/restic-mount
restic mount /tmp/restic-mount

# /tmp/restic-mount/snapshots/ contient un dossier par snapshot
ls /tmp/restic-mount/snapshots/
# Chaque dossier reproduit l'arborescence complète au moment du backup
# Ctrl+C pour démonter
```

### Commandes de maintenance

```bash
# Status du timer
sudo systemctl status restic-backup.timer
sudo systemctl list-timers restic-backup.timer

# Logs du dernier backup
sudo journalctl -u restic-backup.service -e

# Lancer un backup manuellement
sudo systemctl start restic-backup.service

# Statistiques du repository
source /etc/restic/env
restic stats                  # Taille des données restaurables
restic stats --mode raw-data  # Taille réelle dans le bucket (après déduplication)

# Changer le mot de passe du repository
restic key list
restic key add    # Ajouter un nouveau mot de passe
restic key remove <ID>  # Supprimer l'ancien
```

---

## Commandes utiles

```bash
# Status des services
sudo systemctl status tailscaled
sudo systemctl status restic-backup.timer

# Tailscale
tailscale status
tailscale ip -4

# Espace disque PiDrive
df -h /media/pidrive

# Logs SSH (connexions SFTP)
sudo journalctl -u ssh -e
```

---

## Prochaines étapes

- [ ] Monitoring (température, espace disque, uptime)
- [ ] Alertes en cas d'échec du backup (mail, Telegram)
- [ ] Restriction SFTP par chroot (limiter les utilisateurs à `/media/pidrive`)
