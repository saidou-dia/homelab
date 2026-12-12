# 🌐 Réseau

Documentation publique de l'architecture réseau du homelab. La configuration détaillée (adresses des équipements, ports d'administration, règles et objets du pare-feu) est conservée dans une documentation privée.

## Principes

- **Segmentation par VLAN** : chaque fonction (utilisateurs, serveurs, sauvegarde, lab, SOC, applications, bases de données, administration) a son propre réseau.
- **Routage L3 centralisé** : le MikroTik CCR1009 porte les passerelles de tous les VLAN.
- **Filtrage et sortie Internet** : le FortiGate 600D assure le NAT, l'accès WAN et le filtrage.
- **Lien de transit dédié** : le CCR et le FortiGate sont reliés par un lien L3 en /30, séparé des VLAN. Ce lien n'est ni un trunk ni un membre du bridge.
- **Administration séparée** : le VLAN 88 est réservé à l'administration des équipements et des hyperviseurs.

## Rôle des équipements

| Équipement | Rôle |
|------------|------|
| FortiGate 600D | Pare-feu, NAT, WAN, VPN, filtrage |
| MikroTik CCR1009 | Routeur L3, gateways VLAN, trunks vers les hyperviseurs |
| Proxmox PVE1, PVE2, PVE3 | Hyperviseurs reliés au CCR par des trunks |

## Plan d'adressage

| VLAN | Nom | Réseau | Usage |
|------|-----|--------|-------|
| 10 | USERS | 10.0.10.0/24 | Postes utilisateurs simulés |
| 20 | SERVERS | 10.0.20.0/24 | Contrôleurs de domaine, WSUS, serveurs |
| 30 | BACKUP | 10.0.30.0/24 | Proxmox Backup Server |
| 40 | LAB | 10.0.40.0/24 | VMs de test |
| 50 | SOC | 10.0.50.0/24 | Wazuh, Splunk |
| 60 | APP | 10.0.60.0/24 | Applications |
| 70 | DB | 10.0.70.0/24 | Bases de données |
| 88 | MGMT | 192.168.88.0/24 | Administration |

La passerelle de chaque VLAN est l'adresse `.1` du réseau.

## VLAN autorisés par hyperviseur (vérifié)

| Hyperviseur | VLAN |
|-------------|------|
| PVE1 (production) | 20, 60, 70, 88 |
| PVE2 (pré-production / sauvegarde) | 10, 20, 30, 88 |
| PVE3 (lab / SOC) | 40, 50, 88 |

Seuls les VLAN nécessaires sont autorisés sur chaque bridge, ce qui limite la portée d'une VM compromise.

## Flux

**Accès Internet** : VM, passerelle CCR, lien de transit, FortiGate (NAT), WAN.

**Flux inter-VLAN prévus** :
- APP vers DB : MySQL uniquement (TCP 3306)
- SERVERS et BACKUP : flux de sauvegarde (PBS, NFS, SMB, SSH, HTTPS)
- USERS vers SERVERS : NTP, HTTPS, DHCP, Active Directory
- Équipements vers SOC : journaux pour Wazuh et Splunk

**Accès Internet bloqué** : BACKUP et DB.

## Validation

| Test | Résultat attendu | Statut |
|------|------------------|--------|
| Connectivité CCR vers FortiGate (transit) | 0 % de perte | ✅ |
| Accès Internet depuis le CCR et le FortiGate | 0 % de perte | ✅ |
| Accès au réseau d'administration depuis le poste admin | Réponse | ✅ |
| Les bridges Proxmox n'autorisent que les VLAN prévus (`bridge-vids`) | Une ligne par nœud | ✅ |
| Le trafic inter-VLAN traverse le FortiGate et est journalisé | Flux visible dans les logs | ❌ non conforme (routé directement par le CCR) |
| Un flux non autorisé (par exemple LAB vers DB) est refusé | Refus journalisé | ⏳ en cours |
| VLAN BACKUP et DB sans accès Internet | Échec de sortie | ⏳ en cours |

## À documenter

- Schéma détaillé des liens physiques et des ports
- DNS et DHCP
- Stratégie de sauvegarde et de restauration

## Améliorations prévues

- Restreindre aussi les VLAN tagués par port sur le CCR (optionnel)

## Routage et filtrage

- FortiGate 600D : passerelle des VLAN 10 à 70 (port13, VLAN tagués) et filtrage.
- MikroTik CCR1009 : transport des VLAN, passerelle du VLAN 88 (management).
- VLAN 40 (LAB) : isolé ; accès Internet et DNS des contrôleurs de domaine uniquement.
- Autres VLAN internes : règles temporaires permissives, durcissement à faire.

### Liens FortiGate ↔ CCR

| FortiGate | CCR | Rôle |
|---|---|---|
| port12 | ether7 | Transit (VLAN 88 et CCR) |
| port13 | ether6 | Trunk des VLAN 10 à 70 |
