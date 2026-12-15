# Gérer deux machines avec le même playbook

## Objectif
Montrer qu'un même playbook, structuré en rôles, configure plusieurs
machines en une seule commande.

## Mise en place
- Clonage complet de la VM rhel10-ctrl vers rhel10-node2 (VMware)
- Nouvelle identité pour le clone : nom (hostnamectl), clés d'hôte SSH
  régénérées, machine-id réinitialisé, subscription-manager clean puis
  register (clean plutôt qu'unregister pour ne pas désinscrire la
  machine d'origine)
- Adresses fixes (nmcli) : 172.16.218.50 et 172.16.218.51
- Inventaire : deux machines dans le groupe rhel

## Résultats
- Vérification des identités : docs/deux-machines-verification.txt
  (noms, machine-id, adresses et empreintes SSH différents)
- Exécution sur les deux machines, seconde passe :
  docs/ansible-run-2-vm.txt (ok=6 changed=0 failed=0 sur les deux)
- Page personnalisée avec la variable inventory_hostname :
  docs/ansible-run-page-hostname.txt (chaque serveur affiche son nom)

## Ce que j'ai appris
- Un clone partage l'identité de l'original : il faut régénérer les
  clés SSH et le machine-id
- Les adresses DHCP peuvent changer : des adresses fixes sont plus sûres
  pour un inventaire
- Les rôles s'appliquent à toutes les machines d'un groupe, sans
  modifier le code
- inventory_hostname permet de personnaliser le résultat par machine
- ksshaskpass ne sait pas répondre à la question d'empreinte SSH :
  la première connexion se valide avec ssh -o StrictHostKeyChecking=accept-new
