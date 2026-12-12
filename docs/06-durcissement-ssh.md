# Durcissement SSH avec Ansible

## Objectif
Interdire la connexion par mot de passe et celle de root, limiter
les tentatives, et automatiser le tout avec un playbook.

## Méthode
- Snapshot VMware avant la modification (filet de sécurité)
- Vérification préalable : connexion par clé seule fonctionnelle
- Playbook ansible/playbooks/ssh-hardening.yml : dépose
  /etc/ssh/sshd_config.d/00-hardening.conf
- validate: sshd -t refuse de déployer une configuration invalide
- Un handler recharge sshd seulement si le fichier a changé
- Simulation avec --check --diff avant l'application réelle

## Paramètres appliqués
- PermitRootLogin no
- PasswordAuthentication no et KbdInteractiveAuthentication no
- PubkeyAuthentication yes
- MaxAuthTries 3 et LoginGraceTime 30
- X11Forwarding no
- AllowUsers mj

## Résultats
- Avant : docs/ssh-avant.txt (mot de passe accepté, MaxAuthTries 6)
- Après : docs/ssh-apres.txt (mot de passe refusé, MaxAuthTries 3)
- Connexion par mot de passe refusée : docs/ssh-test-mdp.txt
- Connexion root refusée : docs/ssh-test-root.txt
- Seconde exécution du playbook (changed=0) : docs/ansible-run-ssh-2.txt

## Ce que j'ai appris
- sshd lit d'abord les fichiers de sshd_config.d : la première valeur
  trouvée l'emporte, d'où le préfixe 00-
- sshd -T affiche la configuration effective
- Un handler recharge le service sans couper les sessions ouvertes
- Toujours tester le durcissement depuis une seconde session et
  garder un accès de secours (console de la VM, snapshot)
- Les méthodes gssapi restent proposées par défaut sur RHEL
