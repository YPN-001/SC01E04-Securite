⌨️ Challenge

Énoncé E4

Contexte

Vous êtes responsable de l’informatique au sein d’un campus de formation professionnelle (en présentiel 😁).

Le campus compte en permanence environ 500 personnes, entre les salariés (une quinzaine), les formateurs (freelances, formateurs occasionnels) et les apprenants (formation continue et alternance).

La direction vous demande de moderniser l’infrastructure IT du campus pour accueillir de nouveaux services numériques : serveurs fichiers, NAS, firewall, VLAN et accès sécurisé Wi-Fi.

Dans votre service, vous accueillez actuellement un alternant.

Consignes
Vous avez créé la note de cadrage du projet, le WBS et le registre des risques.

Aujourd’hui on prépare la continuité et la reprise d’activité.

Définir un scénario d’incident majeur (panne totale serveur)

Décrire :

- Mesures préventives

- Procédures de reprise

- Responsable et délai de restauration

- Identifier les indicateurs de succès

- Livrable attendu : mini-PRA ou PCA
<br><br>

# Scénario catastrophe - Le courroux du Warlock

Une matinée brumeuse sur le campus. Soudain, le silence studieux est brisé par une horde de fans de Diablo II: Resurrected, vêtus de capes sombres et brandissant des pancartes contre le DLC Reign of the Warlock.<br>
"Non, les quality of life doivent être gratuit pour tous ! Cela fait 25 ans qu'on les réclame !" <br>
 Persuadés, dans leur délire numérique, que nos serveurs hébergent les micro-transactions de Blizzard, ils ont forcé la porte de la salle informatique.<br>

 Le serveur principal, cœur battant de notre infrastructure, a été physiquement vandalisé. Entre les câbles arrachés et un soda "Mana Pot" renversé dans les circuits, c'est la panne totale. Le NAS est muet, les VLAN sont isolés, et le Wi-Fi n'est plus qu'un lointain souvenir. 500 personnes se retrouvent dans le noir numérique.

 A. Mesures préventives (Avant l'invasion)

 - Sécurisation physique : Renforcement de la porte de la salle du serveur avec un accès par badge (et peut-être un peu de sel devant la porte pour les superstitieux).

 - Stratégie de sauvegarde 3-2-1 : Trois copies de données, sur deux supports différents, dont une externalisée (hors de portée des "warlocks" !)
 
 - Redondance matérielle : Utilisation d'un NAS en mode miroir (RAID 1 - Principe : On a deux disques durs identiques. Chaque octet écrit sur le premier est instantanément copié sur le second.)<br> Avantage : Si l'un des fans de Diablo fracasse un disque, le serveur continue de ronronner comme si de rien n'était sur le deuxième disque. On n'a plus qu'à remplacer le disque "blessé", et le "miroir" se reforme tout seul.

 B. Procédures de reprise - PRA (Après le massacre)

1. Isolation : Couper l'alimentation pour éviter les courts circuits (liquide renversé sur matériel)

2. Remplacement : Sortir du stock le serveur de secours (lol, qui pense à en acheter un...), ou en commander en urgence - si le budget le permet

3. Restauration des données : Injecter les sauvegardes externalisées sur le nouveau matériel (c'est le 1 dans "3-2-1")

4. Reconfiguration réseau : Réinjecter les configurations des VLAN et du Firewall sauvegardées sur une clé USB sécurisée.
(Oui, normalement on aurait dû utiliser Ansible / Terraform / ou Puppet et pousser automatiquement dès que le matériel est en ligne ...) Mais là, on avait la clé USB de sauvegarde sur nous et les ports USB étaient encore actifs ! (Faudra penser à les désactiver juste après pour éviter les actes malveillants ... quel scénario !)

C. Responsable et délais de restauration

- Qui devait on appeler ? Forcément moi et l'alternant (qui apprend par la même occasion la gestion de crise par le feu ! Il aura surement envie de revenir)

- RTO (Recovery Time Objective) : 4 heures. C'est le temps maximum que nous nous accordons pour que les formateurs puissent à nouveau accéder à leurs supports (Le contrat avec le campus était prévu ainsi. Oui oui ...)

- RPO (Recovery Point Objective) : 24 heures. Nous acceptions de perdre au maximum les travaux de la veille, grâce à une sauvegarde nocture (C'était dans le contrat, oui oui ...)

<br>

## Indicateurs de succès

Pour savoir si nous avont triompé de cette malédiction (Décrépitude curse lv24 Nécro) : 

- Disponibilité des services : Vérifier si 100% des partages réseaux (NAS) sont à nouveau montés sur les postes clients

- Intégrité des données : Aucun fichier corrompu après le test cheksum ? <br>(```sha256sum nom_du_fichier.xxx``` pour générer l'empreinte)<br>
(```sha256sum -c nom_du_fichier.sha256``` pour vérifier l'empreinte automatiquement en local avec le nouveau fichier)

- Connectivité : Le portail Wi-Fi authentifie à nouveau les 500 utilisateurs (Le portail a été purifié ! 500 héros ont franchi les portes de Sanctuary)






 

