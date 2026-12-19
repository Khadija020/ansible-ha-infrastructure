# Infrastructure web haute disponibilité sécurisée avec Ansible

Projet ENSA Kénitra. Déploiement et durcissement automatisés d'une infrastructure web avec Ansible.

## Architecture

| Machine | Rôle | Adresse IP |
|---|---|---|
| ubuntu-controller | Contrôleur Ansible | 192.168.50.10 |
| web1 | Serveur web Nginx | 192.168.50.11 |
| web2 | Serveur web Nginx | 192.168.50.12 |
| lb1 | Répartiteur de charge HAProxy | 192.168.50.13 |
| kali | Machine d'attaque (tests) | 192.168.50.20 |

Réseau : 192.168.50.0/24 (VMware VMnet5). Systèmes : Ubuntu Server 24.04.

## Structure du projet

    inventory.ini            Inventaire des serveurs
    site.yml                 Playbook principal (déploie tout)
    group_vars/all/vault.yml Secrets chiffrés avec Ansible Vault
    roles/hardening/         Durcissement de sécurité (tous les serveurs)
    roles/nginx/             Serveurs web
    roles/haproxy/           Répartiteur de charge (config générée depuis l'inventaire)
    audits/avant/            Rapports Lynis avant durcissement
    audits/apres/            Rapports Lynis après durcissement
    archives/                Anciens playbooks (avant passage aux rôles)

## Déploiement

Prérequis : Ansible installé sur le contrôleur, clé SSH copiée sur les serveurs.

    ansible-playbook -i inventory.ini site.yml --ask-vault-pass

Le déploiement est idempotent : une seconde exécution donne changed=0.

## Mesures de sécurité (rôle hardening)

- SSH : connexion root interdite, authentification par clé uniquement, 3 essais maximum
- Pare-feu UFW : tout est bloqué sauf SSH (22) et HTTP (80)
- fail2ban : bannissement après 3 échecs de connexion SSH
- Mises à jour de sécurité automatiques
- auditd, paramètres noyau (sysctl), politique de mots de passe
- Désactivation des services et modules noyau inutiles

## Résultats

| Test | Avant | Après |
|---|---|---|
| Score Lynis | 57/100 | 70/100 |
| Force brute SSH (Hydra) | Mot de passe trouvé | Échec |
| Connexion root SSH | Mot de passe demandé | Refusée |
| Panne d'un serveur web | Service maintenu (moins de 1 s) | Inchangé |
| Reconstruction d'un serveur | Manuelle | 1 min 44 s, automatique |

## Sécurité du dépôt

Aucun mot de passe ni clé privée n'est versionné. Les secrets sont chiffrés avec Ansible Vault, et le fichier .gitignore exclut les fichiers sensibles.

## Bonus : HTTPS (EF13)

Une autorité de certification interne (pki/ca.crt) signe le certificat du site. HAProxy assure la terminaison TLS (TLS 1.2 minimum) et redirige tout le trafic HTTP vers HTTPS. La clé privée du site est chiffrée avec Ansible Vault, et les clés de la PKI sont exclues du dépôt.

    curl --cacert pki/ca.crt https://192.168.50.13

## Bonus EF14 : haute disponibilité du répartiteur (Keepalived)

- Second répartiteur `lb2` (192.168.50.14), clone de `lb1`.
- Adresse IP virtuelle `192.168.50.100` partagée par VRRP (rôle `keepalived`).
- `lb1` est MASTER (priorité 101), `lb2` est BACKUP (priorité 100).
- Si HAProxy s'arrête sur `lb1`, l'adresse virtuelle bascule sur `lb2` en quelques secondes.
- Le certificat du site couvre l'adresse virtuelle et les deux répartiteurs.

Accès au site : `curl --cacert pki/ca.crt https://192.168.50.100`

## Secrets

Ce depot public ne contient aucun secret. Pour deployer, creer `group_vars/all/vault.yml` a partir de `vault.yml.example` et `roles/haproxy/files/site.pem`, puis les chiffrer avec `ansible-vault encrypt`.
