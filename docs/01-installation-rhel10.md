# Installation de RHEL 10.3 sous VMware

## Objectif
Créer une machine virtuelle Red Hat Enterprise Linux 10.3 pour
m'entraîner à l'administration système (BTS SIO option SISR).

## Environnement
- Hôte : PC Debian 13
- Hyperviseur : VMware Workstation 17.6.4
- Invité : Red Hat Enterprise Linux 10.3 (Coughlan), VM nommée rhel10-ctrl
- Ressources : 2 vCPU, 3,5Gi de RAM, disque de 30 Gio (NVMe virtuel)
- Réseau : NAT, adresse attribuée par DHCP
- Environnement : Serveur avec GUI (GNOME)

## Étapes
1. Création d'un compte Red Hat Developer (Developer Subscription
   for Individuals, gratuite)
2. Téléchargement de l'ISO DVD x86_64 de RHEL 10.3 (environ 10,9 Gio)
3. Vérification de l'intégrité : la somme SHA-256 calculée correspond
   à celle publiée par Red Hat
   (e75131f850de8baef88d3822c63abe1f66434992be168afed30506906a69ceff)
4. Création de la VM dans VMware : ISO montée, système invité
   Linux / Red Hat Enterprise Linux 9 64-bit (la version 10 n'était pas
   proposée), disque de 30 Gio
5. Démarrage sur l'ISO : le test du média proposé par GRUB s'est
   terminé sans erreur, puis lancement de l'installateur Anaconda
6. Installation : langue française, clavier Anglais (US), disque en
   partitionnement automatique sans chiffrement, utilisateur mj
   administrateur (groupe wheel), compte root désactivé
7. Enregistrement du système : subscription-manager register, puis
   vérification des dépôts BaseOS et AppStream avec dnf repolist
8. Mise à jour : dnf update (noyau 6.12.0-264.14.1 vers 264.20.1),
   redémarrage signalé par dnf needs-restarting, puis vérification
   avec uname -r
9. Nom de la machine : hostnamectl set-hostname rhel10
10. Accès SSH par clé depuis le poste Debian (ssh-copy-id)
11. Snapshot VMware de la machine propre, avant les exercices

## Difficultés rencontrées
- Mauvais réglages proposés par défaut dans l'assistant VMware :
  l'ISO et le système d'une VM précédente (Windows Server) étaient
  présélectionnés. J'ai dû choisir moi-même l'ISO de RHEL et le type
  Linux. VMware ne détectait pas RHEL 10 sur l'image.
- Clavier : l'installateur utilisait la disposition française alors
  que mon clavier est QWERTY (US). Je l'ai corrigée dans Anaconda
  avant de lancer l'installation pour que le mot de passe soit saisi
  avec les bonnes touches.
- Mot de passe sudo : celui de la VM est différent de celui de mon
  poste, même avec le même nom d'utilisateur.
- Erreur Could not open /dev/vmmon après une mise à jour du noyau de
  l'hôte Debian : j'ai installé les en-têtes du noyau
  (linux-headers) puis recompilé les modules avec
  vmware-modconfig --console --install-all.

## Ce que j'ai appris
- Vérifier une image ISO avec une somme de contrôle avant de l'utiliser
- Les modules noyau de VMware doivent être recompilés après une mise à
  jour du noyau de l'hôte
- Chaque machine a ses propres comptes et mots de passe
- Un redémarrage est nécessaire pour utiliser un nouveau noyau
