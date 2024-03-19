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
`options {\
    directory "/var/cache/bind";\
    version "not currently available";\
    allow-query{\
        any;\
    };\
    allow-query-cache{\
        none;\
    };\
    recursion no;\
};\
\
zone "2TL1-7.ephec-ti.be" IN {\
    type master;\
    file "/etc/bind/2TL1-7.zone";\
    allow-transfer{\
        none;\
    };\
};`

## pour entré dans le conteneur
docker exec -it dns /bin/bash\
(ne pas oublir de rajouter nano)\
apt update\
apt install nano\
(ne pas oublier de rajouter dig)\
apt install dig

