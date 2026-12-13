# Structuration en rôles Ansible

## Objectif
Réorganiser les playbooks en rôles réutilisables et paramétrables.

## Structure
- ansible/site.yml : playbook principal qui appelle les rôles
- ansible/roles/apache : installation, service, firewalld, page web
- ansible/roles/ssh_hardening : durcissement SSH (template, validation, handler)
- defaults/main.yml : variables modifiables de chaque rôle
- templates/00-hardening.conf.j2 : modèle Jinja de la configuration SSH

## Résultats
- Exécution du rôle sur la VM déjà configurée : changed=0
  (docs/ansible-run-role.txt)
- Variable surchargée sans modifier le rôle (--check --diff) :
  MaxAuthTries 3 devient 4 (docs/ansible-role-variable.txt)

## Ce que j'ai appris
- Un rôle sépare le code (tasks), les valeurs (defaults) et les
  modèles (templates)
- Un template Jinja génère un fichier à partir de variables
- Une variable passée avec -e l'emporte sur celle de defaults
- Le même rôle pourra configurer plusieurs machines
- Les premiers playbooks restent dans ansible/playbooks/
