# Échec de la Migration vers HTTPS

## Observation de la Problématique 

Lors de la mise en place de notre service web, nous avons réussi à mettre en ligne notre page en http. Par contre, nous avons rencontré des difficulté à passer notre site web en https. La page ne fait que chargé en boucle et ne trouve pas la page au lieu de s'affiché correctement.


## Analyse du Problème et Théorie sur ses Origines

Sachant que le site ne fait que chargé en boucle et que le server Nginx fonctionne toujours même après avoir redémarré, nous pouvons en déduire que ce n'est pas du à une mauvaise configuration de certbot, aussi non il ne ferait que s'afficher en HTTP. D'après les observation j'ai émis deux différentes hypothèse:

* À cause d'une mauvaise manipulation, cela pourrait être un problème au niveau du nom du site mal configurer dans le fichier de zone du DNS.
* Il se peut qu'il y ait un problème au  niveau de la publication des port.

### DIG

Nous tentons premièrement de vérifier si ce n'est pas un problème au niveau du DNS, avec la commande `DIG`

![dig](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/c627700f-9dcd-4c3d-ac94-745ae24ac10c)

Nous Pouvons voir j'ai bien une réponse à ma Query qui est correcte et donc que le problème ne vient pas de là.
Après vérification, cela ne viens pas non plus d'un oubli d'incrémentation après avoir fait une modification dans le fichier de zone.

### Docker Logs Container

Cette fois-ci, Nous pensons que le problème ne peut venir que du Nginx, alors pour avoir plus d'information nous utilisons la commande `docker logs web_projet-nginx_1` après avoir tenté plusieurs fois de rentré dans le site http://blog.l1-7.ephec-ti.be qui s'affiche et www.l1-7.ephec-ti.be qui ne s'affiche pas pour avoir accès aux log docker de notre container Nginx. Nous observons des résultat étrange : 
 
![blog](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/b0762db5-94a4-49b7-884d-d4954d0a554d)

nous ne voyons que les requêtes pour blog et aucune pour www ce qui veux dire que le flux est comme bloqué quelque part.

### Tshark

De ce fait, nous avons décidé d'utilisé Tshark (la version ligne de commande de wireshark) pour faire une capture du flux de paquets entrant sur le port 80 et 443 pour voir ce qu'il se passait. Pour le port 80, nous utilisons la commande `sudo tshark -i eth0 -f "port 80"` et pour le port 443 nous utilisons la commande `sudo tshark -i eth0 -f "port 443"`

* PORT 80 : 
![80ouvert](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/388b731f-3d6b-4cb7-8214-f8e58eef2d47)

On peut observé que l'échange de paquets se fait correctement quand quand je vais sur http://blog.ephec-ti.be

* PORT 443 : 
![443fermer](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/37d4d670-db3a-4e94-a76f-d9a1fbd43c20)

Nous constatons qu'il y a un problème au niveau du flag `SYNC` et donc qu'il n'y a aucun flux de notre VPS qui passe vers le port 443 du server Nginx ou qui soit correctement redirigé du port 80 vers le port 443. 

### Docker PS

Avec la commande `docker ps` ou `docker container ls` nous voyons directement les ports ouvert  des containers et nous réalisons directement que le 443 n'est pas publié et donc que c'est la cause directe à notre problème.

![ps 443](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/2c9ff341-c6f7-4bcb-b29b-b3536bfd5a79)

## Résolution de la Problématique 

Nous arrêtons directement le docker-compose.yml avec la commande `docker-compose down` et nous modifions directement dans la configuration pour publié le port 443 du server web. 

* Avant :
![avant](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/3ad984e6-c663-457a-acb9-88f6f55e244b)

* Après :
![apres](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/4f77bbea-f8b4-41d4-9c73-133066399b5c)

Et maintenant lorsque nous faisons à nouveau un `un docker-compose up` et un `docker container ls` ou bien `docker ps` nous voyons bien que le port est 443 est aussi publié.

![good443](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/978f5af7-5ced-4975-8094-b3ff471edf7d)

 Maintenant, lorsque nous recherchons `www.l1-7.ephec-ti.be`, nous avons une page HTTPS qui s'affiche.





