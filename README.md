cd ~/Desktop/homelab
python3 - << 'EOF'
p = 'README.md'
s = open(p, encoding='utf-8').read()

# 1. Matériel : retirer la colonne Détails et les placeholders
a = s.index('| Équipement | Rôle | Détails |')
b = s.index("## Plan d'adressage VLAN")
s = s[:a] + '''| Équipement | Rôle |
|------------|------|
| FortiGate 600D | Pare-feu, NAT, accès WAN, VPN, filtrage inter-VLAN |
| MikroTik CCR1009 | Routeur L3, gateways des VLAN, trunks vers les hyperviseurs |
| Proxmox PVE1 | Hyperviseur de production |
| Proxmox PVE2 | Hyperviseur de pré-production et de sauvegarde |
| Proxmox PVE3 | Hyperviseur de lab et de SOC |

''' + s[b:]

# 2. Sécurité
s = s.replace('avec filtrage inter-VLAN par le pare-feu.',
              'avec filtrage inter-VLAN par le pare-feu (en cours de validation).')

# 3. Structure du dépôt
for dossier, etat in [('network', 'en cours'), ('virtualization', 'en cours'),
                      ('security', 'en cours'), ('monitoring', 'en cours'),
                      ('database', 'à venir'), ('services', 'à venir'),
                      ('system', 'à venir'), ('docs', 'en cours')]:
    lignes = s.split('\n')
    for i, l in enumerate(lignes):
        if l.startswith(f'| [`{dossier}/`]') and '(en cours)' not in l and '(à venir)' not in l:
            lignes[i] = l.rstrip(' |') + f' ({etat}) |'
    s = '\n'.join(lignes)

# 4. Feuille de route
s = s.replace('- [ ] Compléter les caractéristiques matérielles\n',
              '- [ ] Documenter le DNS et le DHCP\n- [ ] Ajouter les caractéristiques matérielles des hyperviseurs\n')
open(p, 'w', encoding='utf-8').write(s)
EOF
grep -c "à compléter" README.md
grep -n "en cours" README.md
