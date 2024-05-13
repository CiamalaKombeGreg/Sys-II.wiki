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

Cette fois-ci, Nous pensons que le problème ne peut venir que du Nginx, alors pour avoir plus d'information nous utilisons la commande `docker logs web_projet-nginx_1` après avoir tenté plusieurs fois de rentré dans le site blog.l1-7.ephec-ti.be qui s'affiche et www.l1-7.ephec-ti.be qui ne s'affiche pas pour avoir accès aux log docker de notre container Nginx. Nous observons des résultat étrange : 
 
![blog](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/b0762db5-94a4-49b7-884d-d4954d0a554d)

nous ne voyons que les requêtes pour blog et aucune pour www ce qui veux dire que le flux est comme bloqué quelque part.

### Docker PS

Avec la commande `docker ps` ou `docker container ls` nous voyons directement les ports ouvert  des container et nous réalisons directement que le 443 n'est pas ouvert et que c'est donc pour cela que notre site ne s'affiche pas en HTTPS.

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





