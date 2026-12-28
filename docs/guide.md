# Guide de Gná

Installation détaillée, configuration, commandes, API et ajout de machines. Pour l'essentiel, voir le [README](../README.md).

## Installation (Debian / Ubuntu)

Gná tourne en natif : un binaire statique, un service systemd durci, un utilisateur système dédié et PostgreSQL local. Aucun conteneur.

### Avec le paquet .deb (recommandé)

```bash
sudo apt install ./gna-server_0.15.4_amd64.deb   # installe aussi PostgreSQL si besoin
sudo -u gna gna user add admin --admin
```

Le paquet crée l'utilisateur `gna`, la base, `/etc/gna/gna.env` (avec une clé maître neuve, une seule fois) et le service, puis le démarre. **Mise à jour** : la même commande `apt install` avec le nouveau fichier ; la configuration et les données sont conservées et le service redémarré. Désinstallation : `sudo apt remove gna` (les données restent ; `purge` indique comment tout effacer).

Construire le paquet (Go 1.23+, `make`, `dpkg-deb`) : `make deb` (résultat dans `clients/installateurs/`).

### Depuis les sources

```bash
make build                    # tests, puis compile dist/linux/gna et dist/linux/gna-rdp
sudo ./packaging/install.sh   # installe PostgreSQL si besoin, crée l'utilisateur gna, la base, la config et le service
sudo -u gna gna user add admin --admin
```

Puis ouvrir **https://<ip-du-serveur>:8443**, accepter l'avertissement du certificat auto-signé (après avoir comparé son empreinte avec `sudo -u gna gna tls info`), se connecter et scanner le QR code avec une application TOTP (Aegis, 2FAS, Bitwarden, Google Authenticator…).

Ce qui est installé (`install.sh` est relançable sans risque, il ne touche pas à une config ou une base existante) :

| Élément | Emplacement |
|---|---|
| Binaires | `/usr/bin/gna` et `/usr/bin/gna-rdp` (paquet) ou `/usr/local/bin/` (`install.sh`) |
| Configuration (contient la clé maître) | `/etc/gna/gna.env`, droits `root:gna 640` |
| Service | `gna.service` (utilisateur `gna`, sans privilèges, système en lecture seule) |
| Certificat HTTPS auto-signé | `/var/lib/gna/tls/`, créé au premier démarrage |
| Base | PostgreSQL local, base `gna`, connexion par socket Unix sans mot de passe (authentification *peer*) |

Commandes utiles :

```bash
systemctl status gna
journalctl -u gna -f
sudo systemctl restart gna      # après une modification de /etc/gna/gna.env
```

Mise à jour depuis les sources : `make build && sudo ./packaging/install.sh`, ou `make deb` puis `sudo apt install ./clients/installateurs/gna-server_<version>_amd64.deb`.

### Accès réseau et HTTPS

Par défaut, Gná écoute sur toutes les interfaces (`0.0.0.0:8443`) **en HTTPS uniquement**, avec un certificat auto-signé couvrant le nom de la machine et ses adresses IP. Gná refuse d'écouter en HTTP en clair ailleurs que sur `127.0.0.1` : mots de passe et codes TOTP circuleraient en clair sur le réseau.

- Changement d'adresse IP du serveur : `sudo -u gna gna tls regen && sudo systemctl restart gna`
- Vrai certificat (Let's Encrypt, PKI interne) : `GNA_TLS_SELF_SIGNED=false` et renseigner `GNA_TLS_CERT` / `GNA_TLS_KEY` (fichiers lisibles par l'utilisateur `gna`)
- Accès limité à la machine elle-même : `GNA_LISTEN=127.0.0.1:8443`

### Fichier de configuration

Gná lit automatiquement `/etc/gna/gna.env` (ou le fichier indiqué par `GNA_CONFIG`). Les variables d'environnement ont priorité sur le fichier. Gná refuse de démarrer si ce fichier est lisible par tous les utilisateurs.

Les commandes d'administration se lancent sous l'utilisateur `gna` pour lire la configuration : `sudo -u gna gna user list`.

## Commandes

| Commande | Rôle |
|---|---|
| `gna serve` | Démarre le serveur (applique les migrations automatiquement) |
| `gna migrate` | Applique les migrations seules |
| `gna keygen` | Génère une clé maître |
| `gna tls info` | Empreinte, noms couverts et expiration du certificat |
| `gna tls regen` | Régénère le certificat auto-signé |
| `gna user add <nom> [--admin]` | Crée un utilisateur |
| `gna user list` | Liste les utilisateurs (admin, MFA, état) |
| `gna user passwd <nom>` | Change le mot de passe et ferme ses sessions |
| `gna user reset-mfa <nom>` | Réinitialise la MFA (téléphone perdu) |
| `gna user disable` / `enable <nom>` | Désactive ou réactive un compte |
| `gna user unlock <nom>` | Lève un verrouillage |

Le mot de passe est demandé sans écho, ou lu sur l'entrée standard : `echo "…" | sudo -u gna gna user add bob`.

## Configuration

| Variable | Défaut | Rôle |
|---|---|---|
| `GNA_DATABASE_URL` | *obligatoire* | URL PostgreSQL |
| `GNA_MASTER_KEY` | *obligatoire* | Clé de chiffrement, 32 octets en base64 |
| `GNA_LISTEN` | `:8080` | Adresse d'écoute (`0.0.0.0:8443` dans la config installée) |
| `GNA_TLS_SELF_SIGNED` | `false` | HTTPS avec certificat auto-signé généré (`true` dans la config installée) |
| `GNA_TLS_CERT` / `GNA_TLS_KEY` | — | HTTPS avec un certificat fourni (PEM) |
| `GNA_DATA_DIR` | `/var/lib/gna` | Données locales (certificat) |
| `GNA_ALLOW_PLAIN_HTTP` | `false` | Autoriser le HTTP en clair hors localhost (déconseillé) |
| `GNA_COOKIE_SECURE` | `true` | Cookie réservé au HTTPS (forcé à `true` quand Gná sert du HTTPS) |
| `GNA_TRUST_PROXY` | `false` | Lire l'IP client dans `X-Forwarded-For` (derrière un reverse proxy) |
| `GNA_SESSION_TTL` | `12h` | Durée maximale d'une session |
| `GNA_IDLE_TIMEOUT` | `30m` | Verrouillage de la session après inactivité (sauf sessions « Rester connecté sur cet appareil ») |
| `GNA_MFA_REMEMBER` | `4h` | Déverrouillage par mot de passe seul tant que le dernier code TOTP date de moins de cette durée (`off` : code à chaque fois) |
| `GNA_MAX_FAILURES` | `5` | Échecs avant verrouillage |
| `GNA_LOCK_DURATION` | `15m` | Durée du verrouillage |
| `GNA_ISSUER` | `Gná` | Nom affiché dans l'application TOTP |
| `GNA_RECORD_SESSIONS` | `true` | Enregistrer les sessions SSH |
| `GNA_RECORD_VNC` | = `GNA_RECORD_SESSIONS` | Enregistrer les sessions VNC et RDP |
| `GNA_RDP_BRIDGE` | à côté de `gna`, puis `/usr/local/bin/gna-rdp` | Chemin de la passerelle RDP |
| `GNA_CLIPBOARD` | `true` | Copier-coller dans les bureaux à distance |
| `GNA_FILE_TRANSFER` | `true` | Transfert de fichiers RDP (lecteur partagé « Gna ») |
| `GNA_TRANSFER_MAX_MB` | `1024` | Taille maximale du dossier de transfert d'une session |
| `GNA_RECORD_INPUT` | `false` | Enregistrer aussi les frappes clavier |
| `GNA_RECORDING_RETENTION_DAYS` | `90` | Durée de conservation des enregistrements (0 = illimitée) |

## API

| Méthode | Route | Étape requise |
|---|---|---|
| `POST` | `/api/auth/login` | aucune |
| `POST` | `/api/auth/totp/enroll` | `enroll` |
| `POST` | `/api/auth/totp/enroll/confirm` | `enroll` |
| `POST` | `/api/auth/totp/verify` | `mfa` |
| `POST` | `/api/auth/logout` | toute session |
| `POST` | `/api/auth/ping` | aucune (état de la session ; ne compte comme activité que si `active`) |
| `POST` | `/api/auth/unlock` | `locked` |
| `GET` | `/api/me` | toute session, ou jeton d'accès |
| `GET` / `POST` | `/api/me/tokens` | `full` |
| `DELETE` | `/api/me/tokens/{id}` | `full` |
| `GET` | `/api/admin/audit?limit=100` | `full` + admin |
| `GET` | `/api/targets` | `full`, ou jeton d'accès |
| `GET` (WebSocket) | `/api/targets/{id}/ssh?cols=&rows=` | `full` |
| `GET` (WebSocket) | `/api/targets/{id}/vnc` | `full` |
| `POST` | `/api/admin/targets` | `full` + admin |
| `PUT` / `DELETE` | `/api/admin/targets/{id}` | `full` + admin |
| `POST` | `/api/admin/targets/scan` | `full` + admin |
| `GET` | `/api/admin/access-sessions` | `full` + admin |
| `GET` / `POST` | `/api/admin/users` | `full` + admin |
| `POST` | `/api/admin/users/{id}/{promote,demote,disable,enable,unlock,reset-mfa,password,delete}` | `full` + admin |
| `GET` / `POST` | `/api/admin/groups` | `full` + admin |
| `PUT` / `DELETE` | `/api/admin/groups/{id}` | `full` + admin |
| `POST` | `/api/me/password` | `full` |
| `GET` | `/api/admin/recordings/{session}/cast` | `full` + admin |
| `GET` | `/api/admin/recordings/{session}/vnc` | `full` + admin |
| `GET` | `/api/admin/recordings/{session}/search?q=` | `full` + admin |
| `GET` | `/api/admin/recordings/search?q=&days=` | `full` + admin |

## Jetons d'accès et liens directs

### Créer un jeton

Paramètres › **Jetons d'accès** › nom libre (ex. « bureau gungnir ») › **Créer un jeton**. Le jeton (`gna_…`) n'est affiché qu'une fois : le ranger aussitôt dans un gestionnaire de secrets (Andvari). Gná n'en garde que l'empreinte SHA-256. La même section liste les jetons (création, dernière utilisation et IP) et permet de les révoquer.

**Portée** : lecture seule. Un jeton n'est accepté que par `GET /api/targets` (les machines accessibles à son propriétaire) et `GET /api/me` (identité). Il n'ouvre ni terminal, ni bureau, ni SFTP, et ne donne accès à aucune action d'administration : toutes les autres routes n'acceptent que la session du navigateur. Il cesse de fonctionner si le compte est désactivé ou supprimé. Chaque utilisation est inscrite au journal (`api_token.used`, `api_token.denied`, `api_token.created`, `api_token.revoked`) et limitée en débit par adresse IP (30 par minute, 10 d'affilée). 20 jetons au plus par utilisateur.

```bash
curl -fsS -H "Authorization: Bearer gna_…" https://gna.lan:8443/api/targets
```

Avec le certificat auto-signé de Gná, ajouter `--cacert` (fichier exporté depuis le serveur, `/var/lib/gna/tls/`) ou `--pinnedpubkey`.

Réponse : un tableau JSON, une entrée par machine :

```json
[
  {
    "id": 42,
    "name": "srv-web-01",
    "protocol": "ssh",
    "host": "10.0.1.20",
    "port": 22,
    "username": "root",
    "auth_method": "key",
    "host_key": "",
    "description": "Serveur web",
    "keyboard_layout": "",
    "folder": "Serveurs",
    "has_secret": true,
    "created_at": "2026-10-11T01:41:07+02:00",
    "host_key_fingerprint": "SHA256:…",
    "favorite": true
  }
]
```

`protocol` vaut `ssh`, `vnc` ou `rdp` ; `folder` est vide pour une machine sans dossier ; `host_key` est toujours vide avec un jeton. Aucun secret n'est jamais renvoyé. Jeton invalide ou révoqué : `401` ; trop de requêtes : `429` (en-tête `Retry-After`).

### Liens vers une machine

| Lien | Effet |
|---|---|
| `gna://machine/<id>` | ouvre l'application Gná (ou la fenêtre déjà ouverte) sur la session de la machine `<id>` |
| `gna://machine/<id>/ssh`, `/vnc`, `/rdp` | identique (le protocole est celui de la machine) |
| `https://<serveur>:8443/#/machines/<id>` | même chose dans le navigateur |

Sans session ouverte, l'écran de connexion (mot de passe + TOTP) s'affiche d'abord, puis la session de la machine s'ouvre. Une machine inexistante ou non attribuée affiche « Machine introuvable ». Les sessions déjà ouvertes dans l'application restent ouvertes.

Sous Linux, le paquet `gna-app` associe le schéma `gna://` à l'application (`xdg-open gna://machine/42`) ; l'AppImage l'enregistre à son premier lancement ; l'installeur Windows le déclare dans le registre. Exemple de menu rofi :

```bash
curl -fsS -H "Authorization: Bearer $(andvari get gna-jeton)" https://gna.lan:8443/api/targets \
  | jq -r '.[] | "\(.id)\t\(.name)\t\(.protocol)\t\(.folder)"' \
  | rofi -dmenu -p Gná | cut -f1 | xargs -r -I{} xdg-open "gna://machine/{}"
```

## En production

- Toujours en **HTTPS** : certificat auto-signé intégré, vrai certificat, ou reverse proxy local (Gná sur `127.0.0.1` + `GNA_TRUST_PROXY=true`).
- N'ouvrir le port 8443 qu'aux réseaux qui en ont besoin (pare-feu).
- Sauvegarder **la base, `/var/lib/gna/recordings` et la clé maître séparément**. Sans la clé, les secrets et les enregistrements chiffrés sont perdus.
- Ne pas exposer PostgreSQL : il n'écoute que sur la machine par défaut.

## Arborescence

```
gna/
├── server/
│   ├── cmd/gna/              Point d'entrée et commandes CLI
│   ├── internal/
│   │   ├── api/              Routes HTTP, middlewares, limitation de débit, SFTP
│   │   ├── auth/             Connexion et sessions
│   │   ├── config/           Variables d'environnement
│   │   ├── secure/           Argon2id, chiffrement AES-GCM
│   │   ├── totp/             TOTP (RFC 6238)
│   │   ├── store/            PostgreSQL et migrations SQL
│   │   ├── tlsutil/          HTTPS : certificat auto-signé, configuration TLS
│   │   ├── sshproxy/         Connexions SSH sortantes, clé d'hôte épinglée
│   │   ├── vncproxy/         Relais VNC (RFB), authentification côté serveur
│   │   ├── rdp/              Pilotage de la passerelle RDP
│   │   ├── transfer/         Dossiers de transfert des sessions RDP
│   │   ├── recording/        Enregistrements chiffrés (asciicast, VNC) et recherche
│   │   └── web/static/       Interface (HTML/CSS/JS, sans étape de compilation)
│   └── rdpbridge/            Passerelle RDP → VNC (Rust, IronRDP) ; vendor/ : ironrdp-rdpdr corrigé
├── clients/
│   ├── app/                  Application Windows, Linux, Android (Tauri + relais Rust)
│   └── installateurs/        Paquets et installateurs produits
├── packaging/                Paquet Debian (deb/), install.sh, passerelle RDP précompilée
├── scripts/build.sh          Tests + compilation dans dist/linux
├── assets/logo/              Bindrune Gná (bindrune/) et pistes écartées (variantes/)
├── site/                     Site de présentation et de téléchargement
└── docs/                     Architecture, notes de version, captures
```

Voir [architecture.md](architecture.md).

## Ajouter une cible SSH

1. Onglet **Cibles** → **Ajouter une cible** (compte admin).
2. Renseigner l'adresse, le port et l'identifiant, puis le mot de passe ou la clé privée.
3. **Récupérer l'empreinte**, et la comparer avec celle affichée sur la cible : `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`.
4. Enregistrer, puis **Ouvrir le terminal**.

Si la clé d'hôte d'une cible change légitimement (réinstallation), la modifier et récupérer à nouveau l'empreinte.

## Ajouter une cible VNC

Sur la machine cible (exemple Debian + XFCE, avec TigerVNC) :

```bash
sudo apt install tigervnc-standalone-server dbus-x11
vncpasswd                      # 8 caractères max ; « n » pour le mot de passe view-only
printf '#!/bin/sh\nunset SESSION_MANAGER\nunset DBUS_SESSION_BUS_ADDRESS\nexec dbus-launch --exit-with-session startxfce4\n' > ~/.config/tigervnc/xstartup
chmod +x ~/.config/tigervnc/xstartup
tigervncserver -xstartup ~/.config/tigervnc/xstartup -localhost no :1   # port 5901
```

Dans Gná : **Ajouter une cible** → protocole **VNC**, adresse, port (5901 pour l'écran `:1`), mot de passe VNC.

Le flux VNC entre Gná et la cible n'est pas chiffré par le protocole : limiter le port VNC de la cible à l'IP de Gná (pare-feu), ou le garder sur un réseau de confiance.

## Choix techniques

`guacd` (Apache Guacamole) a été retiré des dépôts de Debian 13. Pour rester en natif sans rien compiler en C, le SSH est géré directement par Gná avec la bibliothèque SSH officielle de Go (`golang.org/x/crypto/ssh`) et le terminal xterm.js côté navigateur. Pour le VNC, Gná relaie lui-même le protocole RFB et le navigateur l'affiche avec noVNC. Les fichiers de xterm.js (licence MIT), noVNC (licence MPL-2.0) et asciinema-player (licence Apache 2.0) sont embarqués dans le binaire : aucune ressource externe n'est chargée.
