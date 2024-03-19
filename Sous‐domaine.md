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

On pourrait directement les établir directement dans le conteneur, on a ici choisi de "bind" avec des fichiers externe au conteneur : 
-Fichier "named.conf": 
![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/92528653/47c249fe-85b0-4fc2-ba33-e4d419a80435)

-Fichier ".zone": 
![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/92528653/d3dfe01e-0a4b-446d-9ee9-6800428062b2)

## pour entré dans le conteneur
docker exec -it dns /bin/bash\
(ne pas oublir de rajouter nano)\
apt update\
apt install nano\
(ne pas oublier de rajouter dig)\
apt install dig

