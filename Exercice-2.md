Examen d'entraînement TSSR
Partie 1 : Conception et Administration des Réseaux (40 points)
Exercice 1 : Conception d’un réseau pour une école (20 points) Une école dispose de trois bâtiments : Administration, Enseignement, et Résidences. Chaque bâtiment doit avoir son propre réseau local (LAN) et être interconnecté via un réseau étendu (WAN). Les exigences sont les suivantes :
•	Le bâtiment Administration doit héberger les serveurs principaux (DHCP, DNS, Web, et Mail).
•	La sécurité des données entre les bâtiments est cruciale.
•	Chaque LAN doit avoir des sous-réseaux distincts pour les étudiants, les enseignants, et les services administratifs.
Questions :
1.	Proposez une architecture réseau détaillée pour chaque bâtiment incluant les équipements nécessaires (routeurs, switches, firewall). (10 points)
2.	Décrivez les protocoles que vous utiliseriez pour assurer la communication sécurisée entre les bâtiments et pour segmenter les différents sous-réseaux. (10 points)
Exercice 2 : Configuration d’un serveur FTP sécurisé (20 points) Vous devez installer et configurer un serveur FTP sécurisé sur le réseau du bâtiment Administration.
Questions :
1.	Décrivez les étapes de configuration d’un serveur FTP sécurisé (par exemple, vsftpd) sur une distribution Linux. Incluez la création de comptes utilisateurs et la configuration des permissions. (10 points)
2.	Expliquez comment vous garantiriez la sécurité des transferts de fichiers en utilisant des techniques comme FTPS ou SFTP. (10 points)
Partie 2 : Administration Systèmes et Sécurité (40 points)
Exercice 1 : Automatisation de tâches sous Windows (20 points) Créez un script PowerShell qui automatise la mise à jour des logiciels sur un parc de 50 ordinateurs sous Windows. Le script doit vérifier la disponibilité des mises à jour et les installer automatiquement.
Questions :
1.	Écrivez le script PowerShell qui réalise cette tâche. (10 points)
2.	Expliquez comment vous déployeriez ce script sur l’ensemble des ordinateurs du parc et comment vous vérifieriez que les mises à jour ont été correctement installées. (10 points)
Exercice 2 : Sécurisation d’un réseau Wi-Fi (20 points) L'école souhaite mettre en place un réseau Wi-Fi sécurisé pour les étudiants et le personnel.
Questions :
1.	Décrivez les mesures de sécurité que vous prendriez pour configurer le réseau Wi-Fi afin de protéger les données et de limiter l’accès aux utilisateurs autorisés uniquement. (10 points)
2.	Expliquez comment configurer un portail captif pour authentifier les utilisateurs du réseau Wi-Fi. (10 points)
Partie 3 : Virtualisation et Cloud Computing (20 points)
Exercice 1 : Migration vers une solution de sauvegarde cloud (20 points) L'école souhaite migrer ses solutions de sauvegarde vers une infrastructure cloud pour améliorer la résilience et l’accès aux données.
Questions :
1.	Proposez un plan de migration pour déplacer les sauvegardes actuelles vers une solution cloud (par exemple, AWS S3, Azure Backup). Décrivez les étapes clés de la migration et les outils que vous utiliseriez. (10 points)
2.	Comparez les avantages et les inconvénients d’une solution de sauvegarde cloud par rapport à une solution de sauvegarde traditionnelle sur site. (10 points)
Instructions pour les candidats
•	Vous avez 3 heures pour compléter cet examen.
•	Les réponses doivent être rédigées de manière claire et concise.
•	Vous pouvez utiliser tout matériel de référence nécessaire (livres, notes, internet).
•	N'oubliez pas de bien expliquer vos choix et de justifier vos réponses.
Bonne chance !




_____________________________________
Correction du deuxième examen d'entraînement TSSR
Partie 1 : Conception et Administration des Réseaux (40 points)
Exercice 1 : Conception d’un réseau pour une école (20 points)
1.	Proposition d’architecture réseau pour chaque bâtiment (10 points)
•	Bâtiment Administration :
•	Routeur principal connecté à l’ISP.
•	Firewall.
•	Switchs pour les sous-réseaux (Administration, Enseignants, Étudiants).
•	Serveurs : DHCP, DNS, Web, Mail.
•	Bâtiments Enseignement et Résidences :
•	Routeur connecté à Administration via VPN.
•	Firewall pour chaque bâtiment.
•	Switchs pour les sous-réseaux distincts.
2.	Protocole de communication et sécurité des données (10 points)
•	VPN pour interconnecter les bâtiments.
•	IPSec pour sécuriser les communications.
•	VLAN pour segmenter les réseaux internes.
•	ACL sur les routeurs et switches pour contrôler l’accès.
Exercice 2 : Configuration d’un serveur FTP sécurisé (20 points)
1.	Configuration du serveur FTP sécurisé (10 points)
•	Installer vsftpd : apt-get install vsftpd.
•	Configurer /etc/vsftpd.conf :
plaintext
Copier le code
anonymous_enable=NO local_enable=YES write_enable=YES chroot_local_user=YES ssl_enable=YES rsa_cert_file=/etc/ssl/private/vsftpd.pem rsa_private_key_file=/etc/ssl/private/vsftpd.key 
•	Créer des comptes utilisateurs :
bash
Copier le code
useradd -m student1 echo "student1:password" | chpasswd 
2.	Sécurisation des transferts de fichiers (10 points)
•	Utiliser FTPS :
•	Activer TLS/SSL dans la configuration de vsftpd.
•	Utiliser SFTP (via SSH) :
•	Configurer SSH pour autoriser les connexions SFTP uniquement.
•	sshd_config :
plaintext
Copier le code
Subsystem sftp internal-sftp Match User student1 ChrootDirectory /home/student1 ForceCommand internal-sftp 
Partie 2 : Administration Systèmes et Sécurité (40 points)
Exercice 1 : Automatisation de tâches sous Windows (20 points)
1.	Script PowerShell pour mise à jour des logiciels (10 points)
powershell
Copier le code
$computers = Get-Content -Path "C:\computers.txt" foreach ($computer in $computers) { Invoke-Command -ComputerName $computer -ScriptBlock { Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force Install-Module PSWindowsUpdate -Force Import-Module PSWindowsUpdate Get-WindowsUpdate -AcceptAll -Install -AutoReboot } } 
2.	Déploiement et vérification des mises à jour (10 points)
•	Utiliser **Group



