# Examen d'entraînement TSSR
# Partie 1 : Conception et Administration des Réseaux (40 points)

Exercice 1 : Conception d’un réseau d’entreprise (20 points) Une entreprise dispose de trois sites distants : Paris, Lyon, et Marseille. Chaque site doit avoir un réseau local (LAN) et être interconnecté avec les autres sites via un réseau étendu (WAN). Les exigences sont les suivantes :

•	Chaque site doit avoir au moins deux sous-réseaux : un pour les utilisateurs et un pour les serveurs.

•	Le site de Paris doit être le siège social et héberger les serveurs principaux (DHCP, DNS, et Web).

•	La sécurité entre les sites est une priorité.

# Questions :

1.	Proposez une architecture réseau détaillée pour chaque site incluant les équipements nécessaires (routeurs, switches, firewall). (10 points)

2.	Décrivez les protocoles que vous utiliseriez pour assurer la communication entre les sites et la sécurité des données. (10 points)

# Exercice 2 : Configuration d’un serveur DHCP et DNS (20 points) Vous devez installer et configurer un serveur DHCP et un serveur DNS sur le site de Paris.

# Questions :

1.	Décrivez les étapes de configuration du serveur DHCP pour le sous-réseau des utilisateurs. (10 points)

2.	Configurez un serveur DNS pour résoudre les noms de domaine internes et externes de l’entreprise. Montrez comment ajouter une zone et des enregistrements. (10 points)

# Partie 2 : Administration Systèmes et Sécurité (40 points)

Exercice 1 : Gestion des utilisateurs et des permissions (20 points) Créez un script qui automatise la création d’utilisateurs sur un système Linux. Le script doit aussi définir les groupes et les permissions pour chaque utilisateur.

# Questions :

1.	Écrivez le script en bash qui crée trois utilisateurs (user1, user2, user3) et les ajoute à un groupe nommé staff. Chaque utilisateur doit avoir son propre répertoire personnel avec les permissions appropriées. (10 points)

2.	Expliquez comment vous assureriez que seuls certains utilisateurs ont accès à des fichiers spécifiques en utilisant des permissions et des ACL (Access Control Lists). (10 points)

Exercice 2 : Sécurisation d’un serveur web (20 points) Installez et configurez un serveur web Apache. Mettez en place une politique de sécurité pour protéger le serveur contre les attaques courantes (ex : faille XSS, injection SQL).

# Questions :

1.	Décrivez les étapes d'installation et de configuration de base d'un serveur Apache sur une distribution Linux. (10 points)

2.	Proposez des mesures de sécurité pour protéger le serveur contre les attaques XSS et les injections SQL. (10 points)

# Partie 3 : Virtualisation et Cloud Computing (20 points)

Exercice 1 : Déploiement d’une infrastructure virtualisée (20 points) Concevez une architecture utilisant des machines virtuelles (VM) pour un centre de données. Expliquez les avantages de la virtualisation par rapport à une infrastructure physique.

# Questions :

1.	Mettez en place une solution de virtualisation (ex : VMware, Hyper-V) et montrez comment créer et configurer une VM. (10 points)

2.	Comparez les avantages et les inconvénients de la virtualisation par rapport à une infrastructure physique. (10 points)

# Instructions pour les candidats

•	Vous avez 3 heures pour compléter cet examen.

•	Les réponses doivent être rédigées de manière claire et concise.

•	Vous pouvez utiliser tout matériel de référence nécessaire (livres, notes, internet).

•	N'oubliez pas de bien expliquer vos choix et de justifier vos réponses.

***

# Correction

Correction du premier examen d'entraînement TSSR

Partie 1 : Conception et Administration des Réseaux (40 points)
Exercice 1 : Conception d’un réseau d’entreprise (20 points)

1.	Proposition d’architecture réseau pour chaque site (10 points)

•	Site de Paris (Siège social) :

•	Routeur principal connecté à l’ISP.

•	Firewall pour protéger l'accès réseau.

•	Switchs pour les différents sous-réseaux (utilisateurs, serveurs).

•	Serveurs : DHCP, DNS, Web, Mail.

•	Utilisation de VLANs pour segmenter le réseau (VLAN 10 pour utilisateurs, VLAN 20 pour serveurs).

•	Sites de Lyon et Marseille :

•	Routeur connecté à Paris via VPN pour créer un WAN sécurisé.
•	Firewall pour chaque site.
•	Switchs pour les différents sous-réseaux.
•	VLANs pour segmenter les utilisateurs et serveurs.

2.	Protocole de communication et sécurité des données (10 points)
•	Utilisation de VPN (Virtual Private Network) pour interconnecter les sites via Internet en toute sécurité.
•	Protocole IPSec pour chiffrer les données transitant entre les sites.
•	Routage dynamique (ex: OSPF) pour assurer la redondance et l’optimisation des chemins réseau.
•	Firewall sur chaque site pour filtrer le trafic entrant et sortant.
Exercice 2 : Configuration d’un serveur DHCP et DNS (20 points)
1.	Configuration du serveur DHCP (10 points)
•	Installer le serveur DHCP : apt-get install isc-dhcp-server (sur Debian/Ubuntu).
•	Configurer /etc/dhcp/dhcpd.conf :
plaintext
Copier le code
subnet 192.168.1.0 netmask 255.255.255.0 { range 192.168.1.10 192.168.1.100; option routers 192.168.1.1; option domain-name-servers 192.168.1.2; option domain-name "entreprise.local"; } 
•	Démarrer le service DHCP : systemctl start isc-dhcp-server.
2.	Configuration du serveur DNS (10 points)
•	Installer le serveur DNS : apt-get install bind9.
•	Configurer /etc/bind/named.conf.local pour ajouter une zone :
plaintext
Copier le code
zone "entreprise.local" { type master; file "/etc/bind/db.entreprise.local"; }; 
•	Créer le fichier de zone /etc/bind/db.entreprise.local :
plaintext
Copier le code
$TTL 604800 @ IN SOA ns1.entreprise.local. root.entreprise.local. ( 2 ; Serial 604800 ; Refresh 86400 ; Retry 2419200 ; Expire 604800 ) ; Negative Cache TTL ; @ IN NS ns1.entreprise.local. ns1 IN A 192.168.1.2 www IN A 192.168.1.3 mail IN A 192.168.1.4 
•	Démarrer le service DNS : systemctl start bind9.
Partie 2 : Administration Systèmes et Sécurité (40 points)
Exercice 1 : Gestion des utilisateurs et des permissions (20 points)
1.	Script bash pour créer des utilisateurs et groupes (10 points)
bash
Copier le code
#!/bin/bash groupadd staff for user in user1 user2 user3 do useradd -m -G staff $user echo "$user:password" | chpasswd chmod 700 /home/$user done 
2.	Assurer des permissions spécifiques avec ACL (10 points)
•	Pour définir des permissions spécifiques avec ACL :
bash
Copier le code
setfacl -m u:user1:rwx /path/to/file setfacl -m u:user2:r-- /path/to/file setfacl -m u:user3:rw- /path/to/file 
•	Utiliser getfacl /path/to/file pour vérifier les ACL configurées.
Exercice 2 : Sécurisation d’un serveur web (20 points)
1.	Installation et configuration de base d’Apache (10 points)
•	Installer Apache : apt-get install apache2.
•	Configurer /etc/apache2/sites-available/000-default.conf pour définir le DocumentRoot.
•	Démarrer Apache : systemctl start apache2.
2.	Mesures de sécurité contre XSS et SQL injection (10 points)
•	XSS :
•	Utiliser des en-têtes de sécurité comme Content-Security-Policy.
•	Valider et échapper toutes les entrées utilisateur.
•	SQL Injection :
•	Utiliser des requêtes préparées pour interagir avec la base de données.
•	Valider les entrées utilisateur pour s'assurer qu'elles contiennent les types de données attendus.
Partie 3 : Virtualisation et Cloud Computing (20 points)
Exercice 1 : Déploiement d’une infrastructure virtualisée (20 points)
1.	Mise en place d’une solution de virtualisation (10 points)
•	Installer VMware ESXi ou Microsoft Hyper-V sur le serveur hôte.
•	Créer une VM à l’aide de l’interface de gestion :
•	Assigner CPU, RAM, et stockage.
•	Installer le système d’exploitation invité (ex: Linux ou Windows).
2.	Comparaison virtualisation vs infrastructure physique (10 points)
•	Avantages :
•	Meilleure utilisation des ressources matérielles.
•	Flexibilité et rapidité de déploiement.
•	Réduction des coûts de matériel.
•	Inconvénients :
•	Complexité de gestion.
•	Risque de performances réduites en cas de surcharge de l'hôte.
•	Nécessité de compétences spécialisées.
