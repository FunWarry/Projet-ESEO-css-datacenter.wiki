Diagramme de Gantt du projet (il met un peut de temps a charger, attendez quelques secondes) :

```mermaid
gantt
    dateFormat DD-MM-YYYY
    title Diagramme de Gantt du projet CSS S8
    excludes weekends
    axisFormat %d-%m

    section Planing prévisionnel
        Début projet : milestone, 18-02-2025, 1d
        Présentation au client : milestone, presCli, 25-02-2025, 1d
        1er incrément : milestone, inc1, 01-04-2025, 1d
        2er incrément : milestone, inc2, 07-05-2025, 1d
        3er incrément : milestone, inc3, 11-06-2025, 1d
        
    section Equipe
        Redéfinition du cahier des charges : crit, 18-02-2025, 5d
        Conception PowerPoint et complétion Wiki pour Incrément 1 : crit, 25-03-2025, 01-04-2025
        Fix crash réseau : crit, 21-04-2025, 25-04-2025
        Conception Incrément 2 : crit, 29-04-2025, 07-05-2025
        Conception Incrément 3 : crit, 01-06-2025, 10-06-2025
        
    section Chef de projet
        Création du Gitea : crit, CP1, 18-02-2025, 1d
        Création du diagramme de Gantt : active, CP2, after CP1, 10-05-2025
        Confection du Wiki : active, CP3, after CP1, 10-05-2025
        Tentative d'installation Squashtest : CP4, 28-04-2025, 30-04-2025
        Développement "deployment platform" : active, CP5, after CP4, 4.4w

    section Sécurité
        Apprentissage et compréhension OPNSense : S1, 18-02-2025, 25-02-2025
        Installation OPNSense par VM Vagrant : S2, after S1, 10-03-2025
        Configuration OPNSense : S3, after S2, 22-03-2025
        Changement IP Wan : S4, after S3, 1d
		Accessibilité des sites via port forwarding : S5, after S4, 3d
        Configuration IPS / IDS : S6, after S5, 1.5w
        Renseignements et ajout de Wasuh : S7, after S6, 2w
        Création d'un scripte d'installation OPNSens : S8, after S7, 2w

    section Sauvegarde
        Définition de la politique de sauvegarde : SAV1, 18-02-2025, 25-02-2025
        Mise en place PRA : SAV2, after SAV1, 15-03-2025
        Automatisation et test de la sauvegarde en local : SAV3, after SAV2, 2w
        Création des playbooks et scripts pour la sauvegarde : SAV4, after SAV3, 2.2w
        Mis en place de la solution de sauvegarde sur le réseau : active, SAV5, after SAV4, 4.3w
        
    section Réseau
        Création d'un plan réseau : R1, 18-02-2025, 02-03-2025
        Modification de la configuration physique : R2, after R1, 08-03-2025
        Configuration du routeur et switch : R3, after R2, 14-03-2025
        Création des scripts d'automatisation : R4, after R3, 20-03-2025
		Configuration Spaning tree : R5, after R4, 25-03-2025
        Mis en place des ACL : R6, after R5, 20-04-2025
        Phase de test réseau : R7, after R6, 07-05-2025
        Réécriture ACL : R8, after R7, 2w
        Doc technique : R9, after R8, 1w
        
    section Automatisation
        Recherche sur le fonctionnement d'Ansible : A1, 18-02-2025, 25-02-2025
		Création des premiers scripts de base Vagrant : A2, after A1, 7d
        Création de la VM DNS : A3, after A2, 7d
        Création des VMs WEB : A4, after A3, 4d
		Création des VMs Galera pour BDD : A5, after A4, 3d
        Création des playbooks Ansible : A6, after A5, 1.5w
        Automatisation des VM web, bdd, dns, supervision et sauvegarde : A7, after A6, 1w
        Scripts de lancement des vm dns, web bdd et sauvegarde : A8 , after A7, 0.5w
        Ajout d'un DDNS : A9, after A8, 2w
        Ajout du système Guacamole et VPN : A10, after A9, 1.5w
        Ajout d'un PHPMyAdmin constant : active, A11, after A10, 1w
        
                
    section Supervision
        Recherche sur le fonctionnement de Zabbix : SUP1, 18-02-2025, 25-02-2025
        Installation et configuration de Zabbix : SUP2, after SUP1, 20-03-2025
        Configuration de l'interface Zabbix : SUP3, after SUP2, 25-04-2025
        Fix chutdown brick VM zabbix : crit, SUP4, after SUP2, 2w
        Configuration de l'interface Zabbix : SU5, after SUP3, 2w
```