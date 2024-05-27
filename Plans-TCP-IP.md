
Commandes simples sur les VLAN
Créer un vlan (Création du vlan 10 et du vlan 20)
Switch>enable
Switch#configure terminal
Switch(config)#vlan 10
Switch(config-vlan)#name Marketing
Switch(config-vlan)#exit
Switch>enable
Switch#configure terminal
Switch(config)#vlan 20
Switch(config-vlan)#name Informatique
Switch(config-vlan)#exit
Associer un vlan à une interface (Associer le vlan 10 à une interface et le vlan 20 à une
autre)
Switch>enable
Switch#configure terminal
Switch(config)#interface gigabitEthernet 0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 10
Switch(config-if)#exit
Switch>enable
Switch#configure terminal
Switch(config)#interface gigabitEthernet 0/2
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 20
Switch(config-if)#exit
Afficher la table des vlans et les ports associés aux vlans
Switch>enable
Switch#show vlan
Créer un trunk (un câble pour faire passer plusieurs vlans, on associe le mode trunk à
une interface)
Switch>enable
Switch#configure terminal
Switch(config)#interface gigabitEthernet 0/24
Switch(config-if)#switchport mode trunk
Switch(config-if)#exit
Routage inter-vlan = Communication entre les VLANS : Création de sous-interfaces
virtuelles
Router>enable
Router #configure terminal
Router (config)#interface gigabitEthernet 0/0.10
Router (config-subif)#encapuslation dot1q 10
Router (config-subif)#ip address 192.168.0.62 255.255.255.192
Router (config-subif)#exit
Router>enable
Router #configure terminal
Router (config)#interface gigabitEthernet 0/0.20
Router (config-if)#encapuslation dot1q 20
Router (config-if)#ip address 192.168.0.126 255.255.255.192
Router (config-if)#exit
Annexe A : Commandes Cisco IOS pour implémenter le VTP (à faire
sur les switchs)
Propriétés
C’est un protocole propriétaire Cisco de niveau 2 (802.1Q). L’IEEE a sorti un protocole similaire afin de
permettre cette fonctionnalité entre switchs de constructeurs différents : GVRP (GARP VLAN Registration
Protocol). La norme est IEEE 802.1ak
Fonctionnement
Les messages VTP diffuse des annonces de création, de suppression ou de modification de VLAN. Cette
diffusion s’effectue à travers tous les switchs grâce à une trame niveau 2 avec une adresse de destination MAC
multicast bien particulière qui est 01-00-0C-CC-CC-CC.
Architecture du VTP
Le switch possède 3 modes VTP : client, transparent ou server :
• VTP Server : switch qui crée les annonces VTP
• VTP Client : switch qui reçoit, se synchronise et propage les annonces VTP
• VTP Transparent : switch qui ne traite pas les annonces VTP (non traité ici)
Switch en mode VTP Server
Le switch en mode Server permet à l’administrateur de faire toute modification sur les VLANs et de propager
automatiquement ses modifications vers tous les switchs du réseau.
Switch en mode VTP Client
Le switch en mode Client ne permet pas à l’administrateur de faire des modifications sur les VLANs. Vous
recevez un message d’erreur quand vous essayez de créer un VLAN.
Remarques importantes
• Les messages VTP se propagent sur les liens configurés en Trunk (norme 802.1Q) et pas en Access
• VTP ne gère que la plage de VLAN comprise entre 1 et 1005. La plage étendue 1006 à 4096 n’est pas
supportée. Pour cela, il faut basculer en mode Transparent sur tous les switchs et créer ses VLANS
étendus à la main.
• Il existe 3 versions de VTP, bien vérifier qu’une et une seule version est active sur son réseau pour
éviter les surprises (v1 et v2 incompatibles entre elles)
• La configuration VTP n’est pas visualisable dans la running-config mais est stockée dans le
fichier vlan.dat situé dans la flash (faites un show flash: pour voir le fichier)
Configuration
0. Configuration du port du switch en mode TRUNK (à faire sur le switch 1 dans votre cas)
Switch1(config)#interface fa0/1 (Commentaire : port où le câble d’interconnexion est
entre les deux switchs ou entre un switch et un routeur)
Switch1(config-if)#switchport mode trunk (commentaire : ça autorise tous les vlans)
Switch1(config-if)#switchport trunk allowed vlan 20,30,99 (commentaire : ça autorise
quelques vlans)
1. Configuration domaine VTP qu’on appelle TEST : (à faire sur tous les switchs):
Switch>enable
Switch#configure terminal
Switch(config)#vtp domain TEST
Commentaire : Changing VTP domain name from NULL to TEST
2. Configuration du mode Server (à faire sur le switch 1 dans votre cas):
Switch1(config)#vtp mode server
Commentaire : Device mode already VTP SERVER.
2bis. Configuration du mode Client (à faire sur tous les autres switchs sauf le switch 1 dans votre cas) :
Switch2(config)#vtp mode client
3. activation de la version 2 de VTP (à faire sur tous les switchs):
Switch(config)#vtp version 2
Vérification
Switch1#show vtp status
Voir aussi sur tous les autres switchs excepté le switch 1 dans votre cas, si les vlans se sont propagés
Switch2#show vlan
Annexe B : Commandes Cisco IOS pour implémenter le routage
inter-vlans (à faire sur un routeur)
La liaison entre le switch et le routeur doit être « TRUNK ».
Il faut créer autant de cartes réseaux virtuelles que de vlans à faire communiquer ensemble.
1. Activation de la carte réseau qui accueillera les cartes réseaux virtuelles
Router>enable
Router#configuration terminal
Router(config)#interface fa0/0 (commentaire : fa0/0 est à adapter avec le nom de la carte réseau du routeur)
Router(config-if)#no shutdown
Router(config-if)#exit
Commentaire : la carte réseau physique accueillant les cartes réseaux virtuelles ne doit posséder d’adresse IP.
2. Créer l'interface fa0/0.X
(Commentaire : interface virtuelle X de l'interface physique fa0/0 : ce port virtuel sur la passerelle des postes
du VLAN X : X étant le numéro du vlan (VID))
Router(config)#interface fa0/0.X
Router(config-subif)#encapsulation dot1Q X
Router(config-subif)#ip address @IP MaskEnDécimal
Router(config-subif)#no shutdown
Router(config-subif)#exit
3. Test de la communication inter-vlan (routage entre les vlans)
Il faut avoir une réponse au ping entre machines de VLAN différent (ex : Je pingue le PC1 du vlan20 vers le
PC2 du vlan 40)