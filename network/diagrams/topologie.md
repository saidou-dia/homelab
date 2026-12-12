# Topologie réseau

```mermaid
flowchart TD
  NET((Internet)) --- BOX[Box 192.168.1.1]
  BOX ---|port9| FGT[FortiGate 600D<br>passerelle VLAN 10-70 + filtrage]
  FGT ---|port12 / ether7<br>transit 192.168.99.0/30| CCR[MikroTik CCR1009]
  FGT ---|port13 / ether6<br>VLAN 10-70| CCR
  FGT ---|mgmt / ether5<br>administration| CCR
  CCR ---|ether1-3 trunks| PVE[Proxmox PVE1-3]
  CCR ---|ether4 VLAN 88| ADM[Administration]
```

## Réseaux
| VLAN | Rôle | Réseau | Passerelle |
|---|---|---|---|
| 10 | Utilisateurs | 10.0.10.0/24 | FortiGate |
| 20 | Serveurs (DC1 .203) | 10.0.20.0/24 | FortiGate |
| 30 | Sauvegarde | 10.0.30.0/24 | FortiGate |
| 40 | LAB (isolé) | 10.0.40.0/24 | FortiGate |
| 50 | SOC | 10.0.50.0/24 | FortiGate |
| 60 | Applications | 10.0.60.0/24 | FortiGate |
| 70 | Bases de données | 10.0.70.0/24 | FortiGate |
| 88 | Management | 192.168.88.0/24 | CCR |

## Services
- DHCP : contrôleurs de domaine (relais VLAN 10 sur FortiGate, VLAN 88 sur CCR) ; FortiGate pour le LAB.
- DNS : contrôleurs de domaine.

## Filtrage actuel
- LAB : DNS vers les DC et Internet seulement.
- Autres VLAN internes : tout autorisé entre eux (règles TMP_, temporaires).

## Filtrage cible (pas encore appliqué)
| Source | Destination | Services |
|---|---|---|
| Utilisateurs | Serveurs, APP, DC | NTP, HTTPS, DHCP, AD (+ DNS) |
| APP | DB | MySQL, MS-SQL |
| DB | WSUS | WSUS |
| Serveurs et Sauvegarde | entre eux | NFS, SMB, SSH, HTTPS, PBS |
| Management | tous | SSH, HTTPS, RDP, ping |
| Serveurs | infra de management | SSH, HTTPS |
| Tous | SOC | Wazuh, Splunk |
