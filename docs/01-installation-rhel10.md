# Installation de RHEL 10.3 sous VMware

## Objectif
Créer une machine virtuelle Red Hat Enterprise Linux 10.3 pour
m'entraîner à l'administration système (BTS SIO option SISR).

## Environnement
- Hôte : PC Debian 13
- Hyperviseur : VMware Workstation 17.6.4
- Invité : Red Hat Enterprise Linux 10.3 (Coughlan)
- Disque : 30 Go, réseau NAT

## Étapes
1. Création d'un compte Red Hat Developer (Developer Subscription
   for Individuals, gratuite)
2. Téléchargement de l'ISO DVD x86_64 de RHEL 10.3
3. Vérification de l'intégrité : somme SHA-256 comparée à celle
   publiée par Red Hat (sha256sum)
4. Création de la VM (type Linux, RHEL 9/10 64-bit), ISO montée
5. Installation avec Anaconda : disque en partitionnement
   automatique, utilisateur administrateur (groupe wheel),
   compte root désactivé
6. Enregistrement : subscription-manager register
7. Mise à jour : dnf update, puis redémarrage sur le nouveau noyau
8. Nom de la machine : hostnamectl set-hostname rhel10
9. Accès SSH par clé depuis le poste Debian (ssh-copy-id)

## Difficultés rencontrées
- Clavier QWERTY/AZERTY : mot de passe saisi avec la mauvaise
  disposition, corrigé en choisissant la disposition de mon clavier
  avant de définir le mot de passe
- ISO non sélectionnée dans l'assistant VMware : la VM démarrait
  sur un disque vide, corrigé en créant une nouvelle VM
- Erreur « Could not open /dev/vmmon » après une mise à jour du
  noyau de l'hôte : recompilation des modules avec
  vmware-modconfig --console --install-all
- Mot de passe sudo : celui de la VM est différent de celui du poste

## Ce que j'ai appris
- Vérifier une ISO avant de l'utiliser
- Les modules noyau de VMware doivent être recompilés après une
  mise à jour du noyau de l'hôte
- Chaque machine a ses propres comptes et mots de passe
