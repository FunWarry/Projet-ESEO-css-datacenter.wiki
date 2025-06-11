## Introduction

L'infrastructure est automatisée grâce à **Ansible** et **Vagrant**. Chaque machine virtuelle (VM) est configurée de manière identique, avec l’arborescence suivante sur les serveurs physiques, dans le répertoire `/home/etudis/bureau` :

* **variables/** : Ce dossier contient le fichier `inventory.ini`, qui regroupe toutes les variables nécessaires aux playbooks Ansible.
* **playbook/** : Ce dossier contient les fichiers et rôles nécessaires au déploiement des éléments sur chaque serveur. Le fichier **node.yml** déploie la VM avec la commande `vagrant up`, attend que la connexion SSH soit établie et, par la suite, exécute les rôles Ansible pour configurer la machine.
* **sauvegarde.ansible/** : Ce dossier contient le **Vagrantfile** ainsi que les éléments nécessaires au déploiement de trois machines virtuelles : une pour la sauvegarde, une pour le proxy, et une pour les tests.

## Processus de Déploiement

Le processus de déploiement commence par l'exécution du **Vagrantfile** avec la commande `vagrant up`, ce qui déploie les VMs. Ensuite, **node.yml** prend en charge l'attente de la connexion SSH avant d'exécuter les rôles Ansible sur chaque VM.

## Détails des VMs Déployées dans le Serveur Physique de Sauvegarde

Le dossier **sauvegarde.ansible** est responsable du déploiement de trois machines virtuelles :

1. **VM Sauvegarde** : Cette VM utilise **Borg** pour effectuer les sauvegardes.
2. **VM Proxy** : Cette VM sert de stockage pour les sauvegardes.
3. **VM Client** : Cette VM est utilisée pour les tests.

## Processus Après le Déploiement des VMs

Une fois les VMs déployées, Ansible prend en charge leur configuration.

### Exécution des Scripts Avant les Rôles Ansible

Avant que les rôles Ansible ne soient exécutés, plusieurs scripts sont d'abord exécutés sur chaque machine virtuelle pour préparer la machine :

1. **script\_ssh** : Ce script autorise les connexions SSH avec mot de passe. Il permet d'établir une connexion sécurisée entre le serveur physique et les VMs.
2. **config\_ssh** : Ce script envoie la clé publique de la machine physique vers les VMs. Cela permet une authentification par clé SSH, simplifiant ainsi les connexions futures.
3. **config\_sys** : Ce script configure l'IP de la VM dans le bon masque de sous-réseau. Il garantit que les VMs sont correctement configurées pour communiquer dans le réseau de l'infrastructure.
4. **script\_route** : Ce script ajuste la passerelle (route) de la VM, assurant ainsi la connectivité réseau correcte et l'accès à l'ensemble du réseau.

Ces scripts sont exécutés **avant** les rôles Ansible. Ils préparent la machine virtuelle à être gérée par Ansible et assurent une configuration de base nécessaire à l'exécution des rôles.

### Exécution des Rôles Ansible

Une fois que les scripts ont configuré les machines virtuelles, **Ansible** prend la relève. Les rôles suivants sont appliqués :

1. **Rôle proxy** :

   * Crée un utilisateur nommé **proxy**.
   * Configure un répertoire dédié aux sauvegardes.
   
2. **Rôle sauv** :

   * Crée un utilisateur nommé **backup**.
   * Installe les éléments nécessaires pour le bon fonctionnement de **Borg** (l'outil de sauvegarde).
   * Déploie la clé publique générée sur la VM de sauvegarde et la distribue sur le **proxy** et les autres **machines clientes**. Cela permet à toutes les machines impliquées dans la sauvegarde de communiquer de manière sécurisée entre elles via SSH sans avoir à entrer de mot de passe.
   
3. **Rôle agent_zabbix** :
Le rôle Ansible installe et configure l'agent Zabbix sur chaque machine virtuelle en ajustant le fichier de configuration et en démarrant le service.

Chaque rôle veille à ce que les machines virtuelles soient correctement configurées pour remplir leur fonction spécifique dans l'infrastructure.

#### Accès via SSH

* **Accéder à sauvegarde** :

  ```
  vagrant ssh sauvegarde
  ```

* **Accéder à proxy** :

  ```
  vagrant ssh proxy
  ```

* **Accéder à client** :

  ```
  vagrant ssh client
  ```
