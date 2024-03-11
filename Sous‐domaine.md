# Étape 1: mise en place du conteneur Bind
docker run "\"\
		-d "\"\
        --name=dns "\"\
        -p 53:53/udp "\"\
        -p 53:53/tcp "\"\
        internetsystemsconsortium/bind9:9.18
## pour entré dans le conteneur
docker exec -it dns /bin/bash\
(ne pas oublir de rajouter nano)\
apt update\
apt install nano\
(ne pas oublier de rajouter dig)\
apt install dig

