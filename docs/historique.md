# Historique du développement

Le détail de chaque étape de Gná, de la plus récente à la plus ancienne.

## État : étape 15 — verrouillage, « rester connecté », jetons d'accès, liens directs, charte commune

- **Verrouillage au lieu de déconnexion** : après 30 min sans activité (`GNA_IDLE_TIMEOUT`), la session est verrouillée. Le **mot de passe seul** la déverrouille tant que le dernier code TOTP date de moins de 4 h (`GNA_MFA_REMEMBER`) ; au-delà, connexion complète avec code TOTP. L'expiration absolue (`GNA_SESSION_TTL`, 12 h) ne change pas
- **Rester connecté sur cet appareil** (case à l'écran de connexion) : ni verrouillage ni déconnexion pour inactivité sur ce poste, pour la durée maximale d'une session (12 h) ; mot de passe et TOTP restent demandés à la connexion. Les autres appareils gardent le verrouillage après 30 min
- **L'interface suit l'état du serveur** : toutes les 30 s, elle vérifie la session ; un verrouillage ou une fin de session côté serveur affiche aussitôt l'écran correspondant, puis la même page revient après déverrouillage ou reconnexion
- **Seule l'activité réelle compte** (clavier, souris, toucher, saisie dans un terminal ou un bureau) : laisser la page ouverte ne repousse pas le verrouillage. Les connexions aux machines sont coupées au verrouillage ; un clic sur « Reconnecter » les rouvre après déverrouillage. « Changer d'utilisateur » depuis l'écran de verrouillage ferme la session
- **Jetons d'accès personnels** (Paramètres › Jetons d'accès) : lecture seule de la liste de ses machines par un script ou un menu du bureau, sans mot de passe ni TOTP. Voir [Jetons d'accès et liens directs](guide.md#jetons-daccès-et-liens-directs)
- **Liens directs** : `gna://machine/<id>` ouvre l'application sur la session de cette machine ; `#/machines/<id>` fait de même dans le navigateur
- **Terminal** : Ctrl+Maj+C copie la sélection dans le presse-papiers du poste (Ctrl+C reste l'interruption ^C)
- **Application plus réactive** : le relais local réutilise ses connexions au serveur au lieu d'ouvrir une connexion TLS par requête ; le flou d'arrière-plan et les animations permanentes sont retirés dans l'application (WebKitGTK)

- **Même design que Saga et Andvari** : fonds Nuit / Parchemin, police Noto Sans, rayons 8-12 px, barre du haut translucide, bindrune en tuile, anneau de runes sur l'écran de connexion. L'accent propre à Gná reste le bleu-vert
- **Thèmes communs** aux trois applications : Gná (sombre, par défaut), Écume (clair), Fjord, Saga, Vélin, Nuit, Parchemin, Braise, Givre, ou Automatique (Gná ou Écume selon le système). Les anciens choix (Sombre, Clair, Nord, Dracula, Gruvbox, Solarized) sont convertis automatiquement
- **Application** : l'écran local (choix du serveur, empreinte du certificat) reprend la même carte de connexion que l'interface web, en sombre ou en clair selon le système
- **Même ergonomie que Saga** : pages avec adresse (`#/machines`, `#/sessions`, `#/journal`, `#/parametres` : un rechargement reste sur la page), en-têtes de page, bouton clair/sombre dans la barre du haut, dialogues avec en-tête et ✕, notifications éphémères, états vides illustrés, « / » pour rechercher une machine, identifiant de la dernière connexion prérempli
- **Page Paramètres** (remplace la fenêtre « Mon compte » et les onglets Utilisateurs et Groupes) : menu latéral Compte, Apparence, Commandes, Utilisateurs, Groupes, À propos. Chaque utilisateur s'ouvre sur une fiche avec ses actions (rôle, désactivation, déverrouillage, mot de passe, MFA, suppression) ; la suppression d'une machine ou d'un groupe se fait depuis sa fenêtre de modification
- **Arborescence** alignée sur Saga et Andvari : `server/` (Go + passerelle RDP), `clients/app/` (application), `packaging/` (paquet Debian, `install.sh`), `scripts/build.sh`, `assets/logo/`, `docs/`, `site/` ; binaires dans `dist/linux/`, installateurs dans `clients/installateurs/` (publiés dans les Releases)

## Étape 13 — thèmes et application Linux à jour

- **Thèmes** : « Mon compte » → Thème : Système (suit le réglage clair/sombre de l'ordinateur), Sombre, Clair, Nord, Dracula, Gruvbox, Solarized. Le thème s'applique tout de suite, terminaux et bureaux à distance compris (couleurs ANSI adaptées à chaque thème), et il est **enregistré dans le compte** : il suit l'utilisateur d'un navigateur ou d'un appareil à l'autre
- **Application Linux** (paquet `gna-app`, pour ne plus se confondre avec le paquet serveur `gna`) : téléchargements SFTP et RDP enregistrés dans le dossier Téléchargements (sans écraser un fichier existant, message de confirmation), relais local sur un port stable (les réglages de la page sont conservés d'un lancement à l'autre)

## Étape 12 — organisation, bibliothèque de commandes, espaces de travail

- **Organisation des machines par dossier** : dans le formulaire d'une cible, le dossier se choisit dans une **liste déroulante** des dossiers existants, ou « Nouveau dossier… ». La liste des machines est groupée par dossier (groupes repliables, état mémorisé), avec une **recherche** (nom, adresse, dossier, description). Les anciennes étiquettes ont été fusionnées dans les dossiers (une machine sans dossier a pris sa première étiquette)
- **Favoris** : l'étoile d'une carte place la machine dans le groupe « ★ Favoris », en tête de liste (favoris propres à chaque utilisateur)
- **Bibliothèque de commandes** : menu « Commandes » d'un terminal SSH. Une commande enregistrée part d'un clic dans le terminal actif, ou dans **tous les terminaux synchronisés** si la saisie synchronisée est active (le menu l'indique). Option « exécuter directement » (Entrée) ; les commandes sur plusieurs lignes sont validées ligne par ligne. Gestion (ajout, modification, suppression) depuis ce menu ; bibliothèque propre à chaque utilisateur
- **Espaces de travail** : un ensemble de machines rouvert d'un clic, avec sa disposition (onglets ou mosaïque) et la saisie synchronisée. Création et modification **sans ouvrir de connexion** (« Nouvel espace de travail », « Modifier » : nom, machines, disposition, synchro), ou enregistrement des sessions ouvertes (« Enregistrer l'espace » dans l'écran des sessions)

## Étape 11 — mosaïque et saisie synchronisée

- **Mosaïque** (bouton dans la barre des sessions, dès 2 sessions) : toutes les sessions ouvertes sont visibles en même temps, en grille (2, 4, 9… volets). Un clic sur un volet en fait la session active (barre d'outils, panneaux). Les bureaux VNC/RDP y sont mis à l'échelle sans changer leur résolution ; ils la retrouvent en revenant aux onglets. Le choix est mémorisé dans le navigateur. En mosaïque, les boutons « Fichiers » (SFTP et RDP) et le glisser-déposer sont désactivés, pour ne jamais envoyer un fichier vers la mauvaise machine
- **Saisie synchronisée** (dès 2 terminaux SSH) : ce qui est tapé (ou collé) dans un terminal part dans tous les terminaux cochés « synchro » — pratique pour une même commande sur plusieurs serveurs. Les terminaux concernés ont une bordure orange et le bouton affiche « Synchro active (n) ». Chaque session reste enregistrée et journalisée séparément

## Étape 10 — plusieurs sessions en onglets

- Plusieurs sessions **SSH, VNC et RDP ouvertes en même temps**, chacune dans son onglet ; la même machine peut être ouverte plusieurs fois (« serveur 2 »)
- Les onglets en arrière-plan **restent connectés** (le terminal continue de recevoir, le bureau garde sa taille) ; passer d'un onglet à l'autre est instantané
- Bouton **« Machines »** pour revenir à la liste et ouvrir une autre session sans fermer les autres ; depuis la liste, **« Sessions ouvertes »** (avec leur nombre) ramène aux onglets
- Barre d'outils et panneaux (Fichiers SFTP ou RDP, touches) propres à l'onglet actif ; chaque onglet garde son panneau ouvert et son dossier SFTP
- Point de couleur par onglet (connexion, connecté, déconnecté) et ● rouge si la session est enregistrée ; « ✕ » ferme un onglet, la déconnexion de Gná ferme tout

## Étape 9 — paquet Debian, fichiers SSH (SFTP), logo

- **Paquet .deb du serveur** : `make deb` produit `clients/installateurs/gna-server_<version>_amd64.deb`. Installation et mises à jour avec `sudo apt install ./gna_<version>_amd64.deb` (voir [le guide](guide.md)). Une installation faite avec `install.sh` est reprise automatiquement : configuration, clé maître, base et enregistrements sont conservés
- **Fichiers en SSH (SFTP)** : bouton « Fichiers » du terminal. Parcourir les dossiers de la cible, envoyer (bouton ou glisser-déposer sur le terminal), télécharger, créer un dossier. Tout passe par la connexion SSH du terminal, avec les droits du compte de la cible ; rien n'est stocké sur le serveur Gná. Journalisé (`file.upload`, `file.download`, `file.mkdir`). Désactivé avec `GNA_FILE_TRANSFER=false`
- **Logo** : rune liée de Gná (interface web, favicon, icônes de l'application) ; fichiers sources dans `assets/logo/`
- `gna version` affiche la version installée

## Étape 8 — outils des bureaux à distance

Barre d'outils des sessions RDP et VNC :

- **Copier-coller direct**, dans les deux sens et en UTF-8 (accents, €, emoji…) : ce qui est copié sur la machine distante arrive dans le presse-papiers du poste, et Ctrl+V (ou Maj+Inser) sur le bureau distant colle le presse-papiers du poste. Le collage utilise le collage natif du navigateur : aucune autorisation à donner, quel que soit le navigateur. RDP : canal presse-papiers standard (Windows, xrdp), la touche Ctrl+V est retenue jusqu'à ce que le texte soit arrivé ; VNC : selon le serveur VNC
- **Redimensionnement automatique** : le bureau distant prend la taille de la fenêtre, sans reconnexion (RDP : Windows 8.1 et plus récent, xrdp 0.10 ; VNC : TigerVNC et la plupart des serveurs récents). Sinon, l'image est mise à l'échelle
- **Transfert de fichiers** (RDP) : lecteur partagé « Gna » sur la machine distante (Windows : *Ce PC → Gna sur GNA* ; xrdp : `~/thinclient_drives/Gna`). Depuis le panneau « Fichiers » : envoi (bouton ou glisser-déposer sur le bureau) et téléchargement de ce que la machine distante y dépose. Un dossier par session, supprimé à la fin, taille plafonnée (`GNA_TRANSFER_MAX_MB`). Envois et téléchargements sont journalisés (`file.upload`, `file.download`)
- **Touches** : Ctrl+Alt+Suppr, touche Windows, Alt+Tab, Ctrl+Échap, Windows+L, Impr. écran
- Plein écran, reconnexion

Sécurité : la machine distante est traitée comme non fiable. Le lecteur partagé n'expose que le dossier de la session (chemins `..`, liens symboliques et flux NTFS refusés), les fichiers téléchargés sont servis en pièce jointe. `GNA_CLIPBOARD=false` et `GNA_FILE_TRANSFER=false` désactivent ces outils pour tous (en VNC, le presse-papiers est alors retiré des messages du navigateur).

**Prérequis xrdp** : le paquet Debian gère le lecteur partagé (FUSE) ; l'utilisateur doit pouvoir utiliser FUSE (c'est le cas par défaut).

## Étape 7 — bureau à distance RDP (Windows et xrdp)

Les cibles **RDP** s'ouvrent dans le navigateur comme les cibles VNC, avec les mêmes garanties :

- **Identifiants côté serveur** : Gná lance la passerelle `gna-rdp` (Rust, fondée sur [IronRDP](https://github.com/Devolutions/IronRDP), licence MIT/Apache-2.0) et lui transmet les identifiants par un tube ; le navigateur ne les voit jamais
- **Authentification NLA** (comme Windows l'exige par défaut), ou TLS seul (xrdp)
- **Certificat RDP épinglé** : son empreinte est relevée à l'ajout de la cible (« Récupérer l'empreinte ») ; un autre certificat bloque la connexion
- La passerelle convertit l'écran RDP en flux VNC : affichage noVNC, **enregistrement et relecture** identiques aux sessions VNC, droits d'accès, audit (`rdp.session_start`, `rdp.cert_mismatch`…)
- **Clavier** : chaque caractère est converti en touche physique selon la disposition choisie pour la cible (Français Windows, Français Linux/xrdp, Anglais US), touches mortes comprises (ê, ë, ñ…) ; Unicode en dernier recours
- Compatible xrdp 0.10 (Debian 13) : compression d'xrdp désactivée (mal décodée par IronRDP) et message de réactivation abrégé d'xrdp pris en charge

**Préparer une cible Windows** : activer le Bureau à distance (Paramètres → Système → Bureau à distance), autoriser le compte, ouvrir le port 3389 au seul serveur Gná. Pour comparer l'empreinte du certificat (PowerShell administrateur) :

```powershell
$c=(Get-ChildItem 'Cert:\LocalMachine\Remote Desktop')[0]
[BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($c.RawData)) -replace '-',':'
```

**Cible Linux avec xrdp** : `sudo apt install xrdp`, puis `openssl x509 -in /etc/xrdp/cert.pem -noout -fingerprint -sha256` pour l'empreinte ; choisir le clavier « Français (Linux / xrdp) ».

Limite : pas de son.

**Installation** : `make build` compile la passerelle si Rust ≥ 1.89 est installé (rustup), sinon utilise le binaire précompilé fourni (`packaging/prebuilt/`, Linux x86-64, Debian 13 / Ubuntu 24.04). `install.sh` l'installe dans `/usr/local/bin/gna-rdp`.

## Étape 6 — application Windows, Linux et Android

Application de bureau et mobile (Tauri 2) dans `clients/app/` : l'interface de Gná dans sa propre fenêtre, avec le certificat du serveur **épinglé** (empreinte validée au premier lancement, connexion bloquée s'il change). Voir [clients/app/README.md](../clients/app/README.md).

## Étape 5 — enregistrement des sessions SSH et VNC

- **Chaque session SSH est enregistrée** (tout ce qui s'affiche, horodaté, au format asciicast d'asciinema) ; l'utilisateur voit un indicateur **REC** dans son terminal
- **Fichiers chiffrés** sur le disque avec la clé maître (AES-256-GCM par blocs) : un bloc modifié, déplacé ou supprimé est détecté, et une session interrompue brutalement reste lisible jusqu'aux dernières secondes
- **Relecture** dans l'onglet Sessions (admins) : lecture, pause, vitesse, déplacement dans le temps, export `.cast`
- **Recherche** d'un texte affiché dans toutes les sessions récentes ou dans une seule ; un clic sur un résultat saute au moment correspondant
- Si l'enregistrement est activé mais impossible (disque plein…), **la connexion est refusée** plutôt que d'ouvrir un accès non tracé
- Frappes clavier non enregistrées par défaut (elles contiendraient les mots de passe tapés, ex. `sudo`) ; activables avec `GNA_RECORD_INPUT=true`
- Conservation 90 jours par défaut, puis suppression automatique (tracée dans le journal)
- Chaque relecture et chaque recherche est tracée dans le journal d'audit

**Sessions VNC** : le flux d'écran est enregistré de la même façon (chiffré, refus si impossible, indicateur REC). À la relecture, il est réinjecté dans noVNC, donc l'affichage est identique à la session en direct : lecture, pause, vitesse ×1 à ×16, déplacement dans le temps, et option « Sauter les inactivités » qui raccourcit les moments où l'écran ne bouge pas. Pas de recherche de texte pour le VNC (ce sont des images). Taille indicative : de quelques Mo à quelques dizaines de Mo par heure selon l'activité à l'écran ; désactivable avec `GNA_RECORD_VNC=false`.

## Étape 4 — droits d'accès

- **Utilisateurs gérés depuis l'interface** (onglet Utilisateurs) : création avec mot de passe initial, droits admin, désactivation, déverrouillage, nouveau mot de passe, réinitialisation de la MFA, suppression
- **Groupes** d'utilisateurs
- **Accès aux cibles** accordé par groupe ou par utilisateur (section « Accès » de chaque cible). Les administrateurs ont accès à tout ; un utilisateur ne voit que ses cibles, et une cible non attribuée répond « introuvable »
- **Retrait immédiat** : un terminal ou un bureau ouvert se ferme dans les 30 secondes si l'accès est retiré ou le compte désactivé
- **Mon compte** : chacun change son mot de passe (les sessions sur ses autres appareils sont fermées)
- Garde-fous : un admin ne peut ni se rétrograder, ni se désactiver, ni se supprimer, et il reste toujours au moins un admin actif
- Tout est tracé dans le journal (créations, modifications d'accès, accès refusés…)

## Étape 3 — bureau à distance VNC

- Cibles **VNC** : bureau complet dans le navigateur (noVNC), adapté à la taille de la fenêtre, plein écran, Ctrl+Alt+Suppr
- **Le mot de passe VNC ne quitte jamais le serveur** : Gná s'authentifie lui-même auprès de la cible, puis présente au navigateur une connexion déjà authentifiée
- Mêmes garanties que le SSH : sessions tracées, audit, fermeture si la session Gná expire ou est révoquée
- Message clair si la cible refuse (mauvais mot de passe, méthode de sécurité non gérée…)

## Étape 2 — terminal SSH dans le navigateur

- Cibles SSH gérées par les administrateurs : adresse, identifiant, **mot de passe ou clé privée chiffrés en base** (jamais renvoyés au navigateur)
- **Clé d'hôte épinglée** : l'empreinte est récupérée et vérifiée à l'ajout ; toute clé différente ensuite bloque la connexion (protection contre l'interception)
- Terminal complet dans le navigateur (xterm.js) : couleurs, redimensionnement, copier-coller
- Le navigateur ne parle jamais à la cible : Gná ouvre la connexion SSH et relaie le flux via WebSocket
- Un terminal ouvert se ferme si la session Gná expire, est déconnectée ou si le compte est désactivé
- Historique des sessions d'accès (qui, quelle cible, durée, volume, motif de fin) et événements dans le journal d'audit

## Étape 1 — authentification

- Connexion par identifiant + mot de passe (hash **Argon2id**)
- **TOTP obligatoire** : enrôlement par QR code au premier login, protection contre le rejeu des codes
- Sessions côté serveur : seul le hash du jeton est stocké, jeton renouvelé après la MFA, expiration absolue (12 h) et après inactivité (30 min)
- Verrouillage du compte après 5 échecs (15 min), limitation de débit par IP sur les routes d'authentification
- Secrets TOTP **chiffrés** en base (AES-256-GCM avec une clé maître)
- **Journal d'audit** en ajout seul (un trigger PostgreSQL interdit modification et suppression)
- Protections web : cookie `HttpOnly` + `SameSite=Strict` (+ préfixe `__Host-` en HTTPS), CSP stricte, contrôle de l'origine, corps JSON obligatoire
- Interface web minimale embarquée dans le binaire

## Feuille de route

1. ~~Authentification + MFA~~
2. ~~Terminal SSH dans le navigateur~~
3. ~~VNC et RDP~~
4. ~~Droits d'accès par utilisateur et par groupe~~
5. ~~Enregistrement et relecture des sessions SSH et VNC~~
6. ~~Application Windows, Linux et Android (Tauri)~~
7. ~~RDP (passerelle IronRDP)~~
8. ~~Outils des bureaux à distance : copier-coller, redimensionnement, fichiers, touches~~
9. ~~Paquet Debian, fichiers SSH (SFTP), logo~~
10. ~~Plusieurs sessions en onglets~~
11. ~~Mosaïque et saisie synchronisée (SSH)~~
12. ~~Organisation des machines (dossiers), bibliothèque de commandes, espaces de travail~~
13. ~~Thèmes, mise à jour de l'application Linux~~
14. ~~Verrouillage après inactivité (mot de passe seul pendant 4 h)~~
