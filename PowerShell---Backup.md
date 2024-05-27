# Les scripts sont créés dans des fichiers texte simples. Ils doivent avoir l'extension « .sh ». Un script commence généralement par une ligne spécifiant l'interpréteur (par exemple, #!/bin/bash).

Avant d'exécuter un script, assurez-vous qu'il a les permissions d'exécution requises. Utilisez la commande chmod +x nom_du_script.sh pour ajouter les permissions d'exécution.

Il s’exécute de plusieurs manières :

./nom_du_script.sh

/chemin/vers/le/script/nom_du_script.sh

bash /chemin/vers/le/script/nom_du_script.sh ou bash nom_du_script.sh

source /chemin/vers/le/script/nom_du_script.sh ou source nom_du_script.sh

# Script de sauvegarde - Fichiers Backup1.sh

![image](https://github.com/Exjob76/Tssr/assets/146966831/3f39e926-eb25-4d13-89bb-b5234a7a7beb)

# Script de sauvegarde - fichier backup2.sh

![image](https://github.com/Exjob76/Tssr/assets/146966831/64d18059-0b53-4d71-aa7d-c9111d6ee7fc)

# Planifier l’exécution du script

On exécute ce script tous les soirs à 22 heures.

Étape 1 : on ouvre le fichier de planification de tâches CRON avec la commande de terminal : crontab -e.

Étape 2 : on ajoute la ligne suivante à la fin du fichier :

0 22 * * * /chemin/vers/votre/script.sh

Étape 3 : enregistrer et fermer le fichier.

Étape 4 : On ouvre le fichier de planification de tâches CRON avec la commande de terminal : crontab -e (cela recharge le fichier).

Étape 5 : fermer le fichier s’il s’ouvre.

Étape 6 (facultative) : Vérifier le bon fonctionnement du script et de son exécution programmée en consultant les fichiers journaux de CRON avec la commande de terminal : cat /var/spool/cron/crontabs/UTILISATEUR (Remplacez UTILISATEUR par la valeur)

Exemple : j’ai créé une crontab pour root alors ce sera visible avec la commande :

cat /var/spool/cron/crontabs/root

# Execution des taches

bash backup1.sh






