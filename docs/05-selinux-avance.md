# SELinux avancé : servir un site depuis /srv/monsite

## Objectif
Servir un site depuis un dossier hors de /var/www et comprendre
pourquoi restorecon seul ne suffit pas.

## Scénario
Un site est créé dans /srv/monsite et publié par Apache avec une
directive Alias. Le dossier hérite de l'étiquette var_t, alors
qu'Apache (httpd_t) ne lit que httpd_sys_content_t.

## Commandes utilisées
- ls -Z : étiquettes SELinux
- ausearch -m AVC : lecture des refus
- restorecon -Rv : remise de l'étiquette prévue par la politique
- semanage fcontext -a -t httpd_sys_content_t : règle permanente
- semanage fcontext -l -C : règles locales

## Constats
- Configuration correcte (apachectl configtest : Syntax OK) et
  permissions classiques correctes (-rw-r--r--), mais 403 Forbidden
- Audit : avc: denied { getattr }, scontext=httpd_t, tcontext=var_t
- restorecon seul : aucun changement, car la politique prévoit var_t
  pour /srv/monsite
- Après semanage fcontext puis restorecon : deux éléments relabélisés
  en httpd_sys_content_t (le dossier et index.html), réponse 200 OK

## Fichiers
- Configuration Apache : configs/monsite.conf
- Refus SELinux : docs/selinux-adv-refus.txt
- Règle ajoutée : docs/selinux-adv-regle.txt
- Étiquettes après correction : docs/selinux-adv-apres.txt
- Test depuis le poste hôte : docs/selinux-adv-test-apres.txt

## Ce que j'ai appris
- restorecon applique la politique, il ne la modifie pas : pour un
  dossier hors des chemins prévus, il faut d'abord créer une règle
  avec semanage fcontext
- Une règle semanage est permanente, contrairement à chcon
- Un 403 avec une bonne configuration et de bonnes permissions
  doit faire penser à SELinux
