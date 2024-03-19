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

-Fichier ".zone": 
`$TTL 86400\
@   IN  SOA ns1.ephec-ti.be. admin.ephec-ti.be. (\
            2024031110      ; Serial\
            3600            ; Refresh\
            1800            ; Retry\
            604800          ; Expire\
            86400 )         ; Minimum TTL\
\
; Définition des serveurs de noms\
@   IN  NS  ns1.ephec-ti.be.\
    IN  NS  ns.lx-y.ephec-ti.be.\
\
; Définition des enregistrements A\
@       IN  A   192.168.1.1\
www     IN  A   192.168.1.2\
mail    IN  A   192.168.1.3\
ns.lx-y IN  A   1.2.3.4`

## pour entré dans le conteneur
docker exec -it dns /bin/bash\
(ne pas oublir de rajouter nano)\
apt update\
apt install nano\
(ne pas oublier de rajouter dig)\
apt install dig

