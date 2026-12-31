# Linux Backup & Recovery

## Présentation

Projet personnel de mise en place d'une solution de sauvegarde et de restauration de données entre deux serveurs Linux Ubuntu Server.

L'objectif est de protéger les données d'une infrastructure informatique contre les pertes accidentelles, tout en garantissant leur intégrité et leur disponibilité après restauration.

## Architecture

| Serveur | Adresse IP | Rôle |
|---|---|---|
| CLIENT-SRV | 192.168.1.200 | Serveur source contenant les données |
| BACKUP-SRV | 192.168.1.100 | Serveur centralisé de sauvegarde |

**Environnement :**
- Ubuntu Server 26.04.1 LTS
- Machines virtuelles VirtualBox

## Technologies utilisées

- Linux Ubuntu Server
- OpenSSH
- Authentification SSH par clé
- Rsync
- SCP
- SHA-256
- Bash

## Organisation des données

Les données de l'entreprise sont organisées par département :

```text
/srv/entreprise/
├── Comptabilite/
│   └── rapport.txt
├── Direction/
│   └── document.txt
├── Informatique/
│   └── documentation.txt
└── RH/
    └── personnel.txt
```

## Fonctionnalités réalisées

### 1. Communication sécurisée entre les serveurs

- Configuration de l'authentification SSH par clé.
- Établissement d'une connexion entre CLIENT-SRV et BACKUP-SRV.
- Suppression de la nécessité de saisir un mot de passe à chaque connexion.

### 2. Sauvegarde distante avec Rsync

Transfert des données du serveur source vers le serveur de sauvegarde.

```bash
rsync -avz kali@192.168.1.200:/srv/entreprise/ /srv/backups/entreprise/
```

### 3. Vérification de l'intégrité avec SHA-256

Calcul des empreintes cryptographiques des fichiers sources et sauvegardés.

```bash
find . -type f -exec sha256sum {} \; | sort
```

Comparaison des empreintes pour vérifier que les données transférées sont identiques aux données originales.

**Résultat :** aucune différence détectée entre les empreintes SHA-256 des deux serveurs.

### 4. Test de restauration

Simulation d'une suppression accidentelle d'un fichier sur le serveur source.

Restauration depuis BACKUP-SRV :

```bash
rsync -avz /srv/backups/entreprise/Direction/document.txt kali@192.168.1.200:/srv/entreprise/Direction/
```

Vérification du contenu et de l'empreinte SHA-256 après restauration.

**Résultat :** restauration réussie et intégrité du fichier confirmée.

## Résultats obtenus

- Mise en place d'une sauvegarde centralisée entre deux serveurs Linux.
- Transfert des données avec Rsync.
- Validation de l'intégrité des fichiers grâce à SHA-256.
- Simulation d'une perte de données.
- Restauration réussie depuis le serveur de sauvegarde.

## Évolutions prévues

- Automatisation des sauvegardes avec un script Bash.
- Planification des tâches avec Cron.
- Journalisation des opérations de sauvegarde.
- Gestion des versions et conservation de plusieurs sauvegardes.
- Mise en place d'une politique de rétention.

## Statut du projet

**Phase 1 terminée : sauvegarde et restauration manuelles validées.**

Projet en cours de développement.
