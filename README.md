# Homelab RHEL 10 / Ansible

Environnement d'entraînement à l'administration système Linux, réalisé
dans le cadre de mon BTS SIO option SISR. Une machine virtuelle Red Hat
Enterprise Linux 10.3 est pilotée depuis mon poste Debian, avec une
documentation et des preuves pour chaque exercice.

## Architecture

- Poste de contrôle : Debian 13, Ansible 2.19, Git
- Hyperviseur : VMware Workstation 17.6.4
- Machine gérée : Red Hat Enterprise Linux 10.3 (2 vCPU, 30 Gio de disque)
- Réseau : NAT VMware, accès SSH par clé depuis Debian

## Exercices réalisés

| # | Sujet | Contenu |
|---|-------|---------|
| 1 | [Installation de RHEL](docs/01-installation-rhel10.md) | VM VMware, vérification SHA-256 de l'ISO, enregistrement, mises à jour, SSH par clé |
| 2 | [Serveur web Apache](docs/02-serveur-web-httpd.md) | Installation de httpd, ouverture du port 80 dans firewalld, test avant/après |
| 3 | [SELinux et Apache](docs/03-selinux-httpd.md) | Blocage provoqué (403), lecture de l'audit, correction avec restorecon |
| 4 | [Automatisation avec Ansible](docs/04-ansible-apache.md) | Inventaire, playbook idempotent, exécution avec become |
| 5 | [SELinux avancé](docs/05-selinux-avance.md) | Site dans /srv/monsite, semanage fcontext, restorecon |
| 6 | [Durcissement SSH](docs/06-durcissement-ssh.md) | Clé uniquement, root interdit, playbook avec validation et handler |
| 7 | [Rôles Ansible](docs/07-roles-ansible.md) | Playbooks réorganisés en rôles paramétrables (defaults, template, handler) |
| 8 | [Deux machines](docs/08-deux-machines.md) | Clone, identité propre, adresses fixes, un playbook sur deux serveurs |

## Structure du dépôt

- docs/ : pages de documentation et fichiers de preuves (sorties de commandes)
- ansible/inventory.ini : inventaire des machines
- ansible/playbooks/apache.yml : playbook Apache (dnf, service, firewalld, page web)
- ansible/playbooks/ssh-hardening.yml : durcissement SSH (clé uniquement, root interdit)
- ansible/site.yml : playbook principal qui appelle les rôles
- ansible/roles/ : rôles apache et ssh_hardening
- configs/ : fichiers de configuration récupérés de la VM

## Rejouer le playbook

    ansible -i ansible/inventory.ini rhel -m ping
    ansible-playbook -i ansible/inventory.ini ansible/playbooks/apache.yml --ask-become-pass

L'inventaire utilise l'adresse privée de ma VM (réseau NAT VMware).
À adapter à votre environnement.

## Ce que j'ai appris

- Vérifier une ISO, installer et enregistrer un système RHEL
- Ouvrir un service dans firewalld et tester depuis un autre poste
- Diagnostiquer un refus SELinux avec ausearch et le corriger sans
  désactiver SELinux
- Écrire un playbook idempotent et comprendre become
- Créer une règle SELinux permanente avec semanage fcontext
- Durcir SSH et valider une configuration avant de la déployer
- Structurer l'automatisation en rôles Ansible réutilisables
- Cloner une VM correctement et gérer plusieurs machines avec les mêmes rôles

## Prochaines étapes

