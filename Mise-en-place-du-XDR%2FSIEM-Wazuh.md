1. Connectez-vous sur le pc destiné à la supervision.
2. Téléchargez https://packages.wazuh.com/4.x/vm/wazuh-4.12.0.ova
3. importez la machine dans VirtualBox.
4. avant de lancer celle-ci, changez le contrôleur graphique : dans `Configuration -> Affichage -> Controlleur Graphique` sélectionnez `VMSVGA`.
5. Dans l'onglet `Réseau`, si le mode d'accès réseau n'est pas `Accès par pont`, sélectionnez-le, le nom doit être `eno1` pour avoir accès au réseau.
6. lancez la machine.
7. Dès que vous voyez l'écran de login, entrez l'identifiant et mot de passe
8. Pour plus de sécurité, entrez la commande `passwd` et entrez un mot de passe sécurisé dont vous vous souviendrez
9. Entrez la commande `ip a` 
10. Celle-ci affichera une IP sous `eth0`, entrez celle-ci dans un navigateur internet comme ceci : `https://<IPDeWazuh>`
11. Connectez-vous, l'identifiant et mot de passe par défaut sont tous deux `admin`
12. Un écran d'accueil s'affiche, sur celui-ci se trouve une zone pour ajouter des agents, cliquez dessus, 
13. Pour pouvoir surveiller les machines et détecter des intrusions et activités suspectes il nous faudra installer des agents qui enverront des rapports à la machine Wazuh, voici les IPs des machines sur lesquelles il faudra se connecter :

| Machines    | IPs             |
|-------------|-----------------|
| Firewall    | 192.168.239.251 |
| Web         | 192.168.232.2   |
| BDD         | 192.168.234.2   |
| Sauvegarde  | 192.168.236.2   |
| Supervision | 192.168.238.2   |
| DNS         | 192.168.238.11  |


14. Pour installer les agents dans chaque machine :
	1. dans une fenêtre d'invite de commande, lancez la commande `ssh etudis@<IPMachine>`, cette commande demandera un mot de passe qui est celui de base pour chaque utilisateur "etudis"
	2. Dans la fenêtre endpoints-summary:
		1. sélectionnez `DEB amd64`
		2. Dans le champ de texte sous `Assign a server address` entrez l'IP du site
		3. Dans `Assign an agent name` entrez le nom de la machine
	3. La page nous donne ensuite une commande à lancer pour installer le client Wazuh, dans l'invite de commande dans laquelle vous vous êtes préalablement connecté en SSH, copiez-collez la commande et lancez-la
	4. Après que la commande a fini d’exécuter, exécutez celle située en dessous sur la page web pour lancer l'agent

15. Suivez ces instructions sur chaque machine jusqu'à que toutes aient un agent Wazuh actif.

16. Après avoir installé les agents sur chaque machine, la page web de Wazuh doit proposer un diagramme indiquant le status de chaque agent avec une zone nommée `AGENTS SUMMARY`, Avec la VM OPNSense, il devrait y avoir sept agents actifs.
