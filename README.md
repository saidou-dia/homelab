# 🏠 homelab

Homelab personnel, hébergé à la maison, qui reproduit une petite infrastructure d'entreprise : segmentation réseau par VLAN, pare-feu, virtualisation, sauvegardes et supervision de sécurité (SIEM).

> **Statut** : ce dépôt documente d'abord l'infrastructure existante. L'automatisation (Ansible, Terraform) et les procédures détaillées sont en cours de construction, voir la [feuille de route](#feuille-de-route).

## Sommaire

- [Architecture](#architecture)
- [Matériel et rôles](#matériel-et-rôles)
- [Plan d'adressage VLAN](#plan-dadressage-vlan)
- [Répartition sur les hyperviseurs](#répartition-sur-les-hyperviseurs)
- [Services hébergés](#services-hébergés)
- [Politique de filtrage](#politique-de-filtrage)
- [Structure du dépôt](#structure-du-dépôt)
- [Sécurité](#sécurité)
- [Feuille de route](#feuille-de-route)

## Architecture

Principe : le **MikroTik CCR1009** est la passerelle de tous les VLAN et assure le routage inter-VLAN. Le **FortiGate 600D** assure le filtrage, le NAT et l'accès Internet. Les deux sont reliés par un lien de transit L3 dédié (réseau /30), indépendant des VLAN.

```mermaid
flowchart TD
    NET[Internet] --> FG["FortiGate 600D<br/>Firewall / NAT / VPN"]
    FG -->|"transit L3 /30"| CCR["MikroTik CCR1009<br/>Routeur L3 / gateways VLAN"]
    CCR -->|trunk| PVE1["PVE1 - Production<br/>VLAN 20, 60, 70, 88"]
    CCR -->|trunk| PVE2["PVE2 - Pré-prod / Backup<br/>VLAN 10, 20, 30, 88"]
    CCR -->|trunk| PVE3["PVE3 - Lab / SOC<br/>VLAN 40, 50, 88"]
    CCR -->|access| ADM["PC d'administration<br/>VLAN 88"]
```

> Un schéma plus détaillé (ports, liens physiques) sera ajouté dans `docs/`.

## Matériel et rôles

| Équipement | Rôle |
|------------|------|
| FortiGate 600D | Pare-feu, NAT, accès WAN, VPN, filtrage inter-VLAN |
| MikroTik CCR1009 | Routeur L3, gateways des VLAN, trunks vers les hyperviseurs |
| Proxmox PVE1 | Hyperviseur de production |
| Proxmox PVE2 | Hyperviseur de pré-production et de sauvegarde |
| Proxmox PVE3 | Hyperviseur de lab et de SOC |

## Plan d'adressage VLAN

| VLAN | Nom | Réseau |
|------|-----|--------|
| 10 | USERS | 10.0.10.0/24 |
| 20 | SERVERS | 10.0.20.0/24 |
| 30 | BACKUP | 10.0.30.0/24 |
| 40 | LAB | 10.0.40.0/24 |
| 50 | SOC | 10.0.50.0/24 |
| 60 | APP | 10.0.60.0/24 |
| 70 | DB | 10.0.70.0/24 |
| 88 | MGMT | 192.168.88.0/24 |

La passerelle de chaque VLAN est l'adresse `.1` de son réseau, portée par le CCR.

## Répartition sur les hyperviseurs

| Hyperviseur | Criticité | VLAN | Contenu |
|-------------|-----------|------|---------|
| PVE1 | Critique (production) | 20, 60, 70, 88 | Contrôleurs de domaine, WSUS, applications, bases de données |
| PVE2 | Semi-critique | 10, 20, 30, 88 | Sauvegardes (PBS), postes utilisateurs simulés, serveurs secondaires |
| PVE3 | Isolé | 40, 50, 88 | VMs de test, SIEM (Wazuh, Splunk) |

## Services hébergés

| Service | Rôle | VLAN |
|---------|------|------|
| Windows Server (DC1, DC2) | Active Directory | 20 |
| WSUS | Mises à jour Windows | 20 |
| MySQL / MariaDB, MSSQL | Bases de données | 70 |
| Applications de production | Applications métier de test | 60 |
| Proxmox Backup Server (PBS) | Sauvegarde des VMs | 30 |
| Wazuh | SIEM / HIDS | 50 |
| Splunk | Analyse de logs | 50 |
| VMs de test | Expérimentations | 40 |

## Politique de filtrage (cible)

- **Internet** : accès via le FortiGate avec NAT. Les VLAN BACKUP (30) et DB (70) n'ont pas d'accès direct à Internet.
- **Application vers base de données** : seul le flux MySQL (TCP 3306) du VLAN 60 vers le VLAN 70 est autorisé.
- **Sauvegardes** : flux dédiés entre SERVERS et BACKUP (PBS, NFS, SMB, SSH, HTTPS).
- **Utilisateurs** : accès limité aux services nécessaires (NTP, HTTPS, DHCP, Active Directory).
- **SOC** : le VLAN 50 reçoit les flux nécessaires à la supervision.
- **Lab** : le VLAN 40 est isolé des environnements sensibles.
- **Administration** : réseau de management séparé (VLAN 88), réservé aux postes d'administration.

Les détails de configuration (règles, objets, ports d'administration) ne sont volontairement pas publiés.

## Structure du dépôt

| Dossier | Contenu |
|---------|---------|
| [`network/`](network) | Plan d'adressage, VLANs, routage, schémas (en cours) |
| [`virtualization/`](virtualization) | Configuration des hyperviseurs Proxmox (en cours) |
| [`security/`](security) | Durcissement, politique de filtrage, secrets (en cours) |
| [`monitoring/`](monitoring) | Wazuh, Splunk, alertes (en cours) |
| [`database/`](database) | Bases de données et sauvegardes (à venir) |
| [`services/`](services) | Services hébergés (à venir) |
| [`system/`](system) | Scripts et configurations système (à venir) |
| [`ansible/`](ansible) | Automatisation de la configuration (en cours) |
| [`terraform/`](terraform) | Provisionnement (à venir) |
| [`kubernetes/`](kubernetes) | Orchestration (à venir) |
| [`cloud/`](cloud) | Ressources cloud (à venir) |
| [`docs/`](docs) | Documentation et schémas (en cours) |
| [`.github/workflows/`](.github/workflows) | Pipelines CI/CD |

## Sécurité

- Aucun secret n'est versionné (voir `.gitignore`) : mots de passe, clés, tokens, fichiers d'état Terraform.
- Réseau segmenté par VLAN, avec filtrage inter-VLAN par le pare-feu (en cours de validation).
- Administration depuis un réseau de management dédié.
- Sauvegardes centralisées sur PBS, supervision par Wazuh et Splunk.

## Feuille de route

Suivi détaillé dans le tableau GitHub Projects « Homelab roadmap ».

- [x] Ajouter un `.gitignore`
- [ ] Activer le secret scanning du dépôt
- [ ] Ajouter le schéma réseau détaillé dans `docs/`
- [ ] Vérifier que le trafic inter-VLAN traverse bien le FortiGate
- [ ] Documenter la stratégie de sauvegarde et de restauration (dont copie hors site)
- [ ] Documenter le DNS et le DHCP
- [ ] Ajouter les caractéristiques matérielles des hyperviseurs
- [ ] Automatiser la configuration avec Ansible
- [ ] Ajouter des captures du tableau de bord Proxmox et de la supervision (informations sensibles masquées)
