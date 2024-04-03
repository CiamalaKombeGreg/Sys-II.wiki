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

