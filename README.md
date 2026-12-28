<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-sombre.png">
    <img src="docs/images/logo-clair.png" alt="Gná" width="320">
  </picture>
</p>

<h3 align="center">Vos accès SSH, VNC et RDP dans le navigateur.<br>Un paquet .deb, sans Docker ni guacd.</h3>

<p align="center">
  <a href="../../releases"><img alt="Dernière version" src="https://img.shields.io/github/v/release/Odin-Yggdrasil/Gna?label=version&color=5FB3A1"></a>
  <a href="LICENSE"><img alt="Licence AGPL-3.0" src="https://img.shields.io/badge/licence-AGPL--3.0-5FB3A1"></a>
</p>

<p align="center">
  <a href="https://gna.gjallarbru.ovh">Site</a> ·
  <a href="https://gna.gjallarbru.ovh/docs.html">Documentation</a> ·
  <a href="../../releases">Télécharger</a>
</p>

![Quatre terminaux SSH en mosaïque, avec saisie synchronisée](docs/images/mosaique.png)

Gná est un bastion auto-hébergé : vous vous connectez à Gná, et c'est lui qui ouvre la connexion vers vos machines. Leurs mots de passe et leurs clés restent chiffrés sur le serveur et n'arrivent jamais dans le navigateur.

## Ce qu'il fait

- **Accès** : terminaux SSH, bureaux VNC et RDP (Windows, xrdp), transfert de fichiers en SSH et en RDP
- **Sécurité** : double authentification obligatoire, droits par utilisateur et par groupe, empreinte des machines vérifiée, journal d'audit
- **Enregistrement** : sessions chiffrées sur le disque, à revoir en vidéo, avec recherche de texte en SSH
- **Confort** : onglets, mosaïque, saisie synchronisée sur plusieurs terminaux, commandes enregistrées
- **Applications** : Windows, Linux et Android, en plus du navigateur

## Installation

Il faut un serveur Debian 12+ ou Ubuntu 22.04+ (x86-64). Téléchargez `gna-server_<version>_amd64.deb` depuis les [Releases](../../releases), puis :

```bash
sudo apt install ./gna-server_*_amd64.deb    # installe aussi PostgreSQL si besoin
sudo -u gna gna user add admin --admin       # crée votre compte
sudo -u gna gna tls info                     # affiche l'empreinte du certificat
```

Ouvrez `https://<ip-du-serveur>:8443`. Le certificat est auto-signé : comparez son empreinte avant d'accepter l'avertissement, puis scannez le QR code avec votre application TOTP.

Pour mettre à jour, installez le nouveau paquet de la même façon : vos données et vos réglages sont conservés.

> [!IMPORTANT]
> Sauvegardez la base, `/var/lib/gna/recordings` et la clé maître (dans `/etc/gna/gna.env`), en gardant la clé à part. Sans elle, les secrets et les enregistrements sont perdus.

## Aperçu

| Bureau RDP | Liste des machines |
|---|---|
| ![Bureau RDP dans le navigateur](docs/images/rdp.jpg) | ![Liste des machines, groupées par dossier](docs/images/accueil.png) |

## En savoir plus

- [Guide](docs/guide.md) : configuration, commandes, ajout de machines, API, compilation
- [Architecture](docs/architecture.md) : fonctionnement interne
- [Historique](docs/historique.md) : détail des fonctionnalités, étape par étape

Un bug ou une idée ? [Ouvrez un ticket](../../issues).

## Licence

Gná est un logiciel libre sous licence [AGPL-3.0 ou ultérieure](LICENSE), fourni sans garantie. Les composants tiers gardent [leur propre licence](THIRD-PARTY.md).

<sub>Dans la mythologie nordique, Gná est la messagère de Frigg : elle voyage d'un monde à l'autre.</sub>
