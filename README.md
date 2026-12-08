# 🏠 homelab

Infrastructure personnelle gérée en **Infrastructure as Code** : provisionnement, configuration, orchestration, supervision et sécurité, le tout versionné et reproductible.

> Objectif : un laboratoire proche des pratiques de production pour apprendre, tester et documenter l'administration systèmes, réseaux et sécurité.

## Sommaire

- [Architecture](#architecture)
- [Matériel](#matériel)
- [Structure du dépôt](#structure-du-dépôt)
- [Stack technique](#stack-technique)
- [Services hébergés](#services-hébergés)
- [Démarrage rapide](#démarrage-rapide)
- [Sécurité](#sécurité)
- [Supervision](#supervision)
- [CI/CD](#cicd)
- [Feuille de route](#feuille-de-route)

## Architecture

```
Internet
   │
[ Routeur / Pare-feu ]
   │
[ Switch / VLANs ]
   ├── VLAN gestion       → hyperviseur, accès admin
   ├── VLAN serveurs      → VM, cluster Kubernetes, bases de données
   └── VLAN services/IoT  → applications et équipements isolés
```

Ajoute ici un schéma (draw.io, Excalidraw ou Mermaid) dans `docs/` puis référence-le :

```markdown
![Architecture](docs/architecture.png)
```

## Matériel

| Rôle | Machine | CPU / RAM / Stockage | OS |
|------|---------|----------------------|----|
| Hyperviseur | `<à compléter>` | `<à compléter>` | `<à compléter>` |
| Nœuds Kubernetes | `<à compléter>` | `<à compléter>` | `<à compléter>` |
| Stockage / NAS | `<à compléter>` | `<à compléter>` | `<à compléter>` |
| Réseau | `<à compléter>` | n/a | `<à compléter>` |

## Structure du dépôt

| Dossier | Contenu |
|---------|---------|
| [`ansible/`](ansible) | Playbooks et rôles de configuration des machines |
| [`terraform/`](terraform) | Provisionnement de l'infrastructure |
| [`virtualization/`](virtualization) | Configuration de l'hyperviseur et des VM |
| [`kubernetes/`](kubernetes) | Manifestes et déploiements du cluster |
| [`network/`](network) | Plan d'adressage, VLANs, règles de routage et DNS |
| [`security/`](security) | Durcissement, pare-feu, politiques d'accès |
| [`monitoring/`](monitoring) | Métriques, logs et alertes |
| [`database/`](database) | Configuration et sauvegarde des bases de données |
| [`services/`](services) | Applications auto-hébergées |
| [`system/`](system) | Scripts et configurations système |
| [`cloud/`](cloud) | Ressources cloud et intégrations externes |
| [`docs/`](docs) | Documentation, schémas, procédures |
| [`.github/workflows/`](.github/workflows) | Pipelines CI/CD |

## Stack technique

- **IaC** : Terraform, Ansible
- **Orchestration** : Kubernetes
- **Virtualisation** : `<hyperviseur à compléter>`
- **CI/CD** : GitHub Actions
- **Supervision** : `<outils à compléter>`

## Services hébergés

| Service | Rôle | Emplacement |
|---------|------|-------------|
| `<à compléter>` | `<à compléter>` | `services/<nom>` |

## Démarrage rapide

### Prérequis

- Git, Terraform, Ansible, `kubectl`
- Accès SSH aux machines cibles
- Un fichier de variables local (non versionné), voir [Sécurité](#sécurité)

### Déploiement

```bash
git clone https://github.com/saidou-dia/homelab.git
cd homelab

# 1. Provisionnement
cd terraform
terraform init
terraform plan
terraform apply

# 2. Configuration des machines
cd ../ansible
ansible-playbook -i inventory site.yml --check   # simulation
ansible-playbook -i inventory site.yml

# 3. Déploiement Kubernetes
cd ../kubernetes
kubectl apply -f .
```

> Adapte les chemins et noms de playbooks à ton arborescence réelle.

## Sécurité

- **Aucun secret n'est commité** : mots de passe, clés privées, tokens et fichiers `.tfstate` restent hors du dépôt (voir `.gitignore`).
- Secrets chiffrés avec **Ansible Vault** ou **SOPS** si besoin de les versionner.
- Réseau segmenté par VLAN, accès d'administration restreint.
- Authentification SSH par clé uniquement.
- Mises à jour et durcissement documentés dans [`security/`](security).

## Supervision

Décris ici la chaîne de supervision (collecte des métriques, tableaux de bord, alertes, rétention des logs) et ajoute une capture d'écran de ton tableau de bord dans `docs/`.

## CI/CD

Les workflows de [`.github/workflows/`](.github/workflows) valident le code à chaque push (linting Ansible, `terraform validate`, contrôle des manifestes). Complète avec la liste de tes pipelines.

## Feuille de route

- [ ] Compléter le matériel et les services
- [ ] Ajouter le schéma d'architecture
- [ ] Documenter la stratégie de sauvegarde et de reprise après sinistre
- [ ] Automatiser les tests d'infrastructure

## Licence

`<à choisir, par exemple MIT>`
