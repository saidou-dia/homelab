# 🌐 Réseau

Documentation publique de l'architecture réseau du homelab. La configuration détaillée (adresses des équipements, ports d'administration, règles et objets du pare-feu) est conservée dans une documentation privée.

## Principes

- **Segmentation par VLAN** : chaque fonction (utilisateurs, serveurs, sauvegarde, lab, SOC, applications, bases de données, administration) a son propre réseau.
- **Routage et filtrage centralisés** : le FortiGate 600D porte les passerelles des VLAN 10 à 70 et assure le NAT et l'accès WAN.
- **Transport des VLAN** : le MikroTik CCR1009 relie les hyperviseurs et ne porte que la passerelle du VLAN 88.
- **Administration séparée** : le VLAN 88 est réservé à l'administration des équipements et des hyperviseurs.

## Liens FortiGate ↔ CCR

| FortiGate | CCR | Rôle |
|---|---|---|
| port13 | ether6 | Trunk des VLAN 10 à 70 |
| port12 | ether7 | Transit L3 /30 (VLAN 88 et CCR) |
| mgmt | ether5 | Administration du FortiGate (VLAN 88) |

## Rôle des équipements

| Équipement | Rôle |
|------------|------|
| FortiGate 600D | Gateways VLAN 10 à 70, pare-feu, NAT, WAN, VPN |
| MikroTik CCR1009 | Trunks vers les hyperviseurs, gateway du VLAN 88 |
| Proxmox PVE1, PVE2, PVE3 | Hyperviseurs reliés au CCR par des trunks |

## Plan d'adressage

| VLAN | Nom | Réseau | Usage |
|------|-----|--------|-------|
| 10 | USERS | 10.0.10.0/24 | Postes utilisateurs simulés |
| 20 | SERVERS | 10.0.20.0/24 | Contrôleurs de domaine, WSUS, serveurs |
| 30 | BACKUP | 10.0.30.0/24 | Proxmox Backup Server |
| 40 | LAB | 10.0.40.0/24 | VMs de test |
| 50 | SOC | 10.0.50.0/24 | Wazuh (Splunk prévu) |
| 60 | APP | 10.0.60.0/24 | Applications (prévu) |
| 70 | DB | 10.0.70.0/24 | Bases de données (prévu) |
| 88 | MGMT | 192.168.88.0/24 | Administration |

La passerelle de chaque VLAN est l'adresse `.1` du réseau (FortiGate pour les VLAN 10 à 70, CCR pour le VLAN 88).

## VLAN autorisés par hyperviseur (vérifié)

| Hyperviseur | VLAN |
|-------------|------|
| PVE1 (production) | 20, 60, 70, 88 |
| PVE2 (pré-production / sauvegarde) | 10, 20, 30, 88 |
| PVE3 (lab / SOC) | 40, 50, 88 |

Seuls les VLAN nécessaires sont autorisés sur chaque bridge, ce qui limite la portée d'une VM compromise.

## Flux

**Accès Internet** : VM, CCR (transport du VLAN), FortiGate (passerelle et NAT), WAN.

**Flux inter-VLAN prévus** :
- APP vers DB : MySQL uniquement (TCP 3306)
- SERVERS et BACKUP : flux de sauvegarde (PBS, NFS, SMB, SSH, HTTPS)
- USERS vers SERVERS : NTP, HTTPS, DHCP, Active Directory
- Équipements vers SOC : journaux pour Wazuh (Splunk prévu)

**Accès Internet à bloquer** : BACKUP et DB.

**État actuel** : le LAB est isolé (DNS des contrôleurs de domaine et Internet). Les autres VLAN internes communiquent encore librement (règles temporaires).

## Validation

| Test | Résultat attendu | Statut |
|------|------------------|--------|
| Connectivité CCR vers FortiGate (transit) | 0 % de perte | ✅ |
| Accès Internet depuis le CCR et le FortiGate | 0 % de perte | ✅ |
| Accès au réseau d'administration depuis le poste admin | Réponse | ✅ |
| Les bridges Proxmox n'autorisent que les VLAN prévus (`bridge-vids`) | Une ligne par nœud | ✅ |
| Le trafic inter-VLAN passe par le FortiGate | Passerelles sur le FortiGate | ✅ |
| Flux visibles dans les logs du FortiGate | Entrées dans Forward Traffic | ✅ |
| LAB vers un serveur interne (TCP 445) | Refus | ✅ |
| Un poste du VLAN 10 joint les contrôleurs de domaine à travers le FortiGate (DNS, Kerberos, LDAP, RPC) | Flux accepté et journalisé | ✅ |
| VLAN BACKUP et DB sans accès Internet | Échec de sortie | ⏳ règle en place, à tester |
| Relais DHCP du VLAN 10 via le FortiGate | Adresse obtenue | ⏳ à tester |

## À documenter

- Schéma détaillé des liens physiques et des ports
- DNS et DHCP
- Stratégie de sauvegarde et de restauration

## Améliorations prévues

- Restreindre aussi les VLAN tagués par port sur le CCR (optionnel)
