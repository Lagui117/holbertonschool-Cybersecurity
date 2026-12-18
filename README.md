# Holberton School — Cybersécurité

Mon parcours de spécialisation cybersécurité à Holberton School Thonon-les-Bains : administration Linux, durcissement système, scripts d'audit en Bash et sécurité réseau.

Chaque projet est organisé en tâches pratiques, validées automatiquement, avec des scripts d'audit ou de configuration écrits en Bash.

## Contenu

### Linux Security (`linux_security/`)

| Projet | Thème |
|--------|-------|
| `1x00_linux_fundamentals` | Recherche de fichiers, droits, SUID, partage et audit d'une passerelle |
| `1x01_shell_ops` | Journalisation, comparaison, renommage en masse, anonymisation, nettoyage |
| `1x02_identity_management` | Audit des comptes, UID, groupes et shells ; durcissement SSH ; politique de mots de passe ; audit crypto ; onboarding |
| `1x03_system_visibility` | Visibilité système : processus, zombies, environnement, journaux récents, noyau |
| `1x04_security_automation` | **Sentinel** : agent de surveillance et de réparation automatique en Bash (service et timer `systemd`) |

### Network Security (`network_security/`)

| Projet | Thème |
|--------|-------|
| `2x00_network_fundamentals` | Conversions binaire / décimal, CIDR, masque, adresse réseau, broadcast, plage d'hôtes, passerelle |
| `2x01_network_services` | DNS et DHCP : résolveur, enregistrements A, CNAME, MX, TXT, SOA, DNS inverse, transfert de zone |

## Compétences mobilisées

Bash · Linux (utilisateurs, groupes, permissions, `systemd`) · SSH · DNS / DHCP · audit et durcissement · automatisation

## Projet à voir en priorité

[`1x04_security_automation`](linux_security/1x04_security_automation) : un agent qui surveille le système et applique des corrections tout seul, avec ses fichiers de service pour tourner en arrière-plan.
