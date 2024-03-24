# Étape 1: mise en place du conteneur Bind

***

La commande de base pour arrive à un résultat rapide et lancer un conteneur docker :
`docker run "\"\
		-d "\"\
        --name=dns "\"\
        -p 53:53/udp "\"\
        -p 53:53/tcp "\"\
        internetsystemsconsortium/bind9:9.18`

Mais ce cela nous renverras un conteneur sans configuration de son fichier .zone et .conf

On pourrait les établir directement dans le conteneur, on a ici choisi de "bind" avec des fichiers externe au conteneur : 

-Fichier "named.conf":

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/92528653/47c249fe-85b0-4fc2-ba33-e4d419a80435)

-Fichier ".zone":

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/92528653/38db51b5-0e22-429c-b92f-8078ae648fca)

Nous mettons les fichiers dans un dossier communs où nous allons lancer une nouvelle commande pour créer le conteneur avec ces fichiers: 
`docker run \
      -d \
      --name=dns \
      -p 53:53/udp \
      -p 53:53/tcp \
      --mount type=bind,source=<host directory>/named.conf,target=/etc/bind/named.conf \
      --mount type=bind,source=<hostdirectory>/<zonefile>.zone,target=/etc/bind/<zonefile>.zone \
      internetsystemsconsortium/bind9:9.18
      named -g -u bind`


## pour entré dans le conteneur
docker exec -it /dns /bin/bash
* apt update
* apt install nano
* apt install dig

On peut ensuite créer une image pour retenir la configuration si nécessaire : 
`docker container commit <nom-container> <nom-image>`

Il nous faudra maintenant délégué la zone de notre vps pour pouvoir y avoir accès depuis l'extérieur : 

`l1-7    IN    NS    ns.l1-7.ephec-ti.be.`

`ns.l1-7 IN    A     54.37.8.12`

# Étape 2: Sécurisation DNSSEC

On rajoute les lignes pour activer le DNSSEC dans le fichier named.conf dans la zone correspondant : 

`inline-signing yes;`

Cela nous permettra de stocké les signature dans un fichier l1-7.signed.

`dnssec-policy default;`

Ce dernier va activer le DNSSEC avec ses paramètres par défaut.

Il se peut qu'il y est un problème dans la génération des fichiers, cela est notre cas, nous allons donc mettre le fichier **.zone** dans un sous-dossier : 

`/etc/bind/l1-7/l1-7.zone`

Il faut aussi donner les permission d'écriture au processus bind via à la commande **chmod**.

Le retour du resource record DS est : 

> l1-7.ephec-ti.be. IN DS 5448 13 2 06412BBA87E014189428675B62E28D16CA01B7CBF888785373801AB5C80C8E78

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/92528653/3ad09f8e-59f0-4248-a3c5-cf08bd2c659e)
