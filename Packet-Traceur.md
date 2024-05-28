# Cisco Packet Tracer

## 1-Positioner le plan (ordi’s, switch’s, porteurs)

## 2-Positionerles Ip’s, Lan, Wan sur le plan (Identification)

## 3-Renseigner les Ip’s

## 4-Renomer les postes

Enable

Conf T

Hostname R1

Do Wr

## 5-Créer les Vlan’s sur switch

Vlan 10

Name Vlan 10

Vlan 11

Name Vlan11

Exit 
Sh Vlan Brief

## 6-Configurer les Interfaces sur le Switch, répéter les Config sur l’ensemble des Interfaces 

Int Fao/1

SwitchPort Mode Acess

SwitchPort Acess  Vlan 10

Do Wr

Exit

Sh Vlan Brief 

Int Go/1

Switchport Mode Trunk

Do Wr

Exit

Sh Vlan Brief 	

Sh Int Trunk

## 7-Configurer routeur, répéter la config pour le nombre de Ip’s

Enable

Conf T 

Int G0/0.10 (etc...)

Encapsulation Dot1Q 10

Ip Adress 112.168.10.1  255.255.255.0

Do Wr

No Shut

Exit

End

Sh Run

## 8-Configurer Ip Interface Routeur G0/0.10  répéter sur les restant G0/0.11

Enable

Conf T

Int G0/0
	
Ip Adress 209.165.200.225  255.255.255.252

No Shut

Do Wr

## 9-Configurer les routes inter Vlan sur les routeurs répéter le nombre de Routeurs

Enable

Conf T

Ip Route 192.168.10.0  255.255.255.0  209.165.200.225 

Ip Route 192.168.11.0  255.255.255.0  209.165.200.225 

Do Wr

![image](https://github.com/Exjob76/Tssr/assets/146966831/c5861202-4b3c-4302-b296-adab665dff41)

![image](https://github.com/Exjob76/Tssr/assets/146966831/71d3974b-8773-4df4-8d65-f39eb36a6174)

![image](https://github.com/Exjob76/Tssr/assets/146966831/7b3d68c2-7711-447b-9a32-171fe76ba2e7)

![image](https://github.com/Exjob76/Tssr/assets/146966831/edf2ed1c-5522-433e-874b-2dad4d6d85e3)

show interface vlan

show interface trunck

show mac-address-table
