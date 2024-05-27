# Les scripts sont créés dans des fichiers texte simples. Ils doivent avoir l'extension « .sh ». Un script commence généralement par une ligne spécifiant l'interpréteur (par exemple, #!/bin/bash).

Avant d'exécuter un script, assurez-vous qu'il a les permissions d'exécution requises. Utilisez la commande chmod +x nom_du_script.sh pour ajouter les permissions d'exécution.

Il s’exécute de plusieurs manières :

./nom_du_script.sh

/chemin/vers/le/script/nom_du_script.sh

bash /chemin/vers/le/script/nom_du_script.sh ou bash nom_du_script.sh

source /chemin/vers/le/script/nom_du_script.sh ou source nom_du_script.sh

# Script de sauvegarde - Fichiers Backup1.sh
!/bin/bash
-#Vérifier si l'utilisateur exécute le script en tant que root
if [ "$EUID" -ne 0 ]; then
  echo "Ce script doit être exécuté en tant que root."
  exit 1
fi

-#Répertoire de sauvegarde
backup_dir="/SauvegardeDesProfils"

-#Créer le répertoire de sauvegarde s'il n'existe pas
mkdir -p "$backup_dir"

-# Obtenir l'horodatage au format YYYYMMDD_HHMMSS 
timestamp=$(date +"%Y%m%d_%H%M%S")

-# Parcourir tous les profils d'utilisateurs
for user in /home/*; do
    if [ -d "$user" ]; then
        echo "Utilisateur trouvé : $(basename $user)"

    -# Chemin du répertoire de l'utilisateur
    user_dir="$user"

    -# Nom de l'archive de sauvegarde
    backup_file="$backup_dir/$user_$timestamp.tar.gz"

    -# Créer une archive compressée du répertoire utilisateur
    tar -czvf "$backup_file" "$user_dir"

    echo "Sauvegarde de $user dans $backup_file"
  fi
done
echo "Sauvegarde des profils utilisateurs terminée.

# Script de sauvegarde - fichier backup2.sh
!/bin/bash
-# Vérifier si l'utilisateur exécute le script en tant que root
if [ "$EUID" -ne 0 ]; then
  echo "Ce script doit être exécuté en tant que root."
  exit 1
fi

-# Répertoire de sauvegarde
backup_dir="/SauvegardeDesProfils"

-# Créer le répertoire de sauvegarde s'il n'existe pas
mkdir -p "$backup_dir"

-# Obtenir l'horodatage au format YYYYMMDD_HHMMSS 
timestamp=$(date +"%Y%m%d_%H%M%S")

mkdir -p $backup_dir/$timestamp
-# Sauvegarder tous les profils dans le répertoire
for user in /home/*; do
    if [ -d "$user" ]; then
        echo "Utilisateur trouvé : $(basename $user)"
	cp -r $user/ $backup_dir/$timestamp
        echo "Sauvegarde de $user dans $backup_dir/$timestamp"
    fi
done
