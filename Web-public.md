# Mise en place des pages web

## Etape 1 site Web dynamique 
 * Création d'un dossier web
 * Lancement d'un container docker nginx et modification du fichier /etc/nginx/nignx.conf
 * Ajout d'un fichier nginx.conf dans le dossier web avec et ajout d'un dossier html
 * Création du dossier www et blog dans le dossier html
 * Ajout de fichiers html dans les dossiers www et blog avec un code pour tester l'affichage

### Config /web/nginx.conf
   ![nginxconf](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/4be4e12e-7757-46ed-99a2-8f5de6f14857)

### Config /etc/nginx/nginx.conf
   ![Capture](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/35bc0f9d-3d3f-4f01-944a-8ad7456d7ab9)

### Code html
   ![Capture](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/e1c414fc-9dec-4400-a458-81db98f9f751)

## Etape 2 database

* Création du dossier db
* Création d'un finchier woodytoys.sql 
* Exécution création de la DB avec ses données grâce à la commande mysql -h 172.17.0.4 -u root -p mypass < woodytoys.sql
* Lancement d'un container MariaDB
* Accès à la MariaDb avec mysql -h 172.17.0.4 -u root -p
* Commande "use woodytoys" pour accéder à la db woodytoys
* Commande "show tables;" pour voir les tables
* Commande pour voir les données "select * from products"

### Code DB dans woodytoys.sql
![Capture](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/d0f95c2b-02e8-44f4-9d81-34a28596c3f6)

### MariaDB
![Capture](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/355d3558-5503-4894-aea3-d80195112a05)

Utilisé les commandes suivant pour créer un utilisateur et donné les droit que de lecture : 
 
```
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```

## Etape 3 modifier scripte php

dans votre scripte php modifier l'utilisateur root qui se connecte par le nouvelle utilisateur
ensuite modifier bien votre docker compose pour que séparer votre nginx de votre db en deux network docker nommés et dans les deux réseaux doit se trouver le container php.

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/6e775960-4bb4-453c-b322-fc464b575eed)


ATTENTION n'oublier pas de changer dans le code php l'ip du container web et dans nginx.conf l'ip du container php

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/5af15b4f-d80b-46f5-80a6-035eee6ee67e)

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/42e41a0a-0c17-49a5-a272-8c0140db35ff)


## Etape 4 certification ssl

1. Utilisez certbot pour mettre en place une certification https, 
2. Créez des volumes dans le docker-compose avec letsencrypt pour ne perdre les certification à chaque fois que le container à un problème. 
3. La commande `certbot certonly --manual --preferred-challenges=dns --email \<votre email\> --agree-tos -d \*.lx-y.ephec-ti.be` vous donner un token,
4. Mettre le token avec le record txt dans le dns `_acme-challenge.l1-7.ephec-ti.be. IN TXT "<TOKEN>"` 
5. N'oubliez pas d'incrémenter le sérial et relancer le dns avec `docker restart`.
6. Ouvrez le port 443 en publique et vérifié que la redirection du port 80 vers le 443 est bien configurer dans votre nginx.conf (´nginx -t´ pour vérifier si la config est correct).

![image](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/1ac34760-9cdd-4148-823c-973208f97dfc)

