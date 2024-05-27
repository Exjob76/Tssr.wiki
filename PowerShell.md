Création du dossier /Script/AD_USERS a la racine de C:\ pour le
placement du fichier « ListeUsers.xlsx » fournit pour l’exercice

Conversion du fichier « ListeUsers.xlsx » en fichier « ListeUsers.csv »
Enregistrer sous (CSV[separateur:point-virgule]

Liste

Nom | Prenom | Secteur
-- | -- | --
Allen | Fallon | DI
Gloria | Alvin | VM
Rebekah | Isaiah | RH
Vladimir | Lars | SC
Warren | Reed | SC
Shelby | Deacon | RH
Simon | Fletcher | RH
Laith | Tad | FC
Yasir | Amela | SC
Basia | Calvin | DI
Fulton | Gil | VM
Griffith | Cairo | VM
Steven | Diana | RH
Winifred | Xander | SC
Maile | Ingrid | FC
Vance | Reuben | SC
Katell | Geoffrey | FC
Charles | Ori | VM
Hedley | Maxine | VM
Jared | Carolyn | FC
Couto | Joao | INFO


Script

# Importer les données
$CSVFile = "C:\Script\AD_USERS\ListeUsers.CSV"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

# Définir les secteurs et leurs codes correspondants
$Secteurs = @{
    "DI" = "Développement & Ingénierie"
    "VM" = "Vente & Marketing"
    "SC" = "Support Client"
    "RH" = "Ressources Humaines"
    "FC" = "Finance & Comptabilité"
    "INFO" = "Informatique"
}

# Parcourir les données du CSV
Foreach($Utilisateur in $CSVData){
    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurLogin = ($UtilisateurPrenom).Substring(0,1).ToLower() + "." + $UtilisateurNom.ToLower()
    $UtilisateurEmail = "$UtilisateurLogin@tvs.lan"
    $UtilisateurMotDePasse = "Admin123$"
    $UtilisateurSecteurCode = $Utilisateur.Secteur
    $UtilisateurSecteur = $Secteurs[$UtilisateurSecteurCode]

    # Vérifier la présence de l'utilisateur dans l'AD
    if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin}){
        Write-Warning "L'identifiant $UtilisateurLogin existe déjà dans l'AD"
    }
    else{
        # Vérifier si l'UO existe pour le secteur, sinon la créer
        $OU = "OU=$UtilisateurSecteur,OU=Employés,DC=tvs,DC=lan"
        if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$UtilisateurSecteur'")){
            New-ADOrganizationalUnit -Name $UtilisateurSecteur -Path "OU=Employés,DC=tvs,DC=lan"
        }

        # Créer l'utilisateur
        New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurLogin `
                    -UserPrincipalName "$UtilisateurLogin@tvs.lan" `
                    -EmailAddress $UtilisateurEmail `
                    -Title $UtilisateurSecteur `
                    -Path $OU `
                    -AccountPassword (ConvertTo-SecureString $UtilisateurMotDePasse -AsPlainText -Force) `
                    -ChangePasswordAtLogon $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurLogin ($UtilisateurNom $UtilisateurPrenom)"
    }
}


