# 1. Identification des biens à protéger

## 1.1 Schéma :

![Blank diagram](https://github.com/CiamalaKombeGreg/Sys-II/assets/92528653/7f204a77-bb84-4535-a981-c2b9ecea50ae)

### FireWall

Nous avons placer un firewall avec `ufw` dans notre dans notre vps ne laissant passé que le port `49153` permettant de connecter en SSH depuis un utilisateur à distance à l'adresse IP de notre machine `54.37.8.12`.

### Ports publique

En rouge vous pouvez voir chacun des ports publié pour chacun des containeurs.

### Subnet

Pour une raison d'isolation et de sécurité, des sous-réseaux ont été configuré via l'utilisation d'un docker compose pour pouvoir séparés les containers entre eux. Cela peut se faire quand l'on se rend compte de l'inutilité de relié la base de donnée au **serveur NGINX** car les donnée sont pris en compte et géré par le **seveur PHP** entre les deux.

On utilise donc ici, deux sous-réseuaux qui sont le sous-réseau du NET prenant en compte le serveur NGINX et PHP et le sous-réseaux isolée de la DB, ne comprenant que le **serveur PHP** et **la base de donnée Maria DB**.

## 1.2 Serveur VPS :

Les serveurs VPS constituent l'infrastructure principale hébergeant tous les conteneurs Docker. Il est impératif de garantir sa sécurité contre tout accès non autorisé. Plusieurs mesures peuvent être mise en place pour empêcher ces infractions (firewall, ssh,...).

## 1.3 Conteneurs Docker :

Chaque conteneur Docker représente un bien à protéger :
- **Nginx :** Serveur Web hébergeant des sites web.
- **Serveur DNS :** Assurant la résolution DNS pour l'infrastructure.
- **Serveur de messagerie :** Gérant les e-mails pour le domaine.
- **Base de données (Maria DB) :** Stockant des données sensibles.
- **Serveur PHP :** Exécutant des applications web dynamiques.

## 1.4 Données :

Des données critiques et confidentielles peuvent être retrouver notamment dans la **base de donnée** et le **serveur mail**. Cela peut aller de donnée personnelles à des configurations importantes qui doivent impérativement être protégé.

Des dispositifs peuvent être mise en place pour empêcher l'accès d'utilisateurs suspect à certains centenaires, par exemple, désactiver l'utilisateur _Root_ de la base de donnée et configurer un mot de passe fort.

## 1.5 Réseaux Docker :

Les réseaux Docker, comme ceux séparant Nginx, PHP et la base de données, doivent être sécurisés pour limiter l'accès non autorisé entre les conteneurs. Il en advient de positionner la base de donner dans une zone réseau non-accessible par le public, certains serveurs devront pour leur cas être positionner dans une DMZ (Zone démilitarisé).

# 2. Vulnérabilités et menaces

## 2.1 Versions des logiciels :

Les images utilisées pour les conteneurs sont toutes les dernières versions disponibles, ce qui est en soi une bonne pratique de sécurité. Cependant, il est important de notifier que l'image du serveur DNS n'est pas la dernière disponible, ce qui peut présenter des risques de sécurité. Cela vient du fait que les dernières versions peuvent présenter un danger majeur et présent à cause de potentielle faille, **elle sont en théorie plus exposé et moins stable.**

## 2.3 Derniers rapports de sécurité des images :

   - Nginx: [Rapport de sécurité](https://snyk.io/test/docker/nginx)
   - Serveur de messagerie: [Rapport de sécurité](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/)
   - PHP: [Rapport de sécurité](https://snyk.io/test/docker/php)
   - MariaDB: [Rapport de sécurité](https://snyk.io/test/docker/mariadb)


## 2.4 Potentielle faille de sécurité dans l'infrastructure :

### 2.4.1 Infrastructure
  - Dû au faite que nous utilisons un serveur privée distant pour l’infrastructure, tous problèmes revenant du physique relève de OVH. Cela nous rend dépend du matériel, de l’état physique, du milieu météorologique et de la configuration apporté par le service OVH sur notre serveur.

Le serveur utilisé, étant externe, rend le communication dépendant d’internet. On pourrait se retrouver dans des cas concrets de panne :
 * Réseau
 * Matériel
 * Electrique

### 2.4.2 VPS 
- **Dénie de Service (DDOS)** : C'est une attaque par déni de service qui à pour but de rendre indisponible un service en noyant la cible de requêtes.
- **Bruteforce** : C'est une attaque qui vise à deviner les identifiants de connexion d'un hote en essayant une multitude combinaisons de noms d'utilisateur et de mots de passe.
- **Intégrité des hôtes** : Cette menace concerne la compromission de l'intégrité des utilisateurs ayant accès aux VPS.

### 2.4.3 DNS 
- **Accès au service en tant que root** : Si un utilisateur malveillant parvient à accéder au service DNS en tant que root, il a la capacité de compromettre l'intégrité et la disponibilité du système DNS.
- **ID Spoofing** : L'usurpation d'identité (ID spoofing)  permet à un attaquant de se faire passer pour un serveur DNS légitime.
- **Cache Poisoning** : Cela consiste à introduire des enregistrements DNS falsifiés dans le cache d'un serveur DNS.
- **Tunnelling DNS** : Les attaquants se servent ici du traffic DNS pour établir des communications avec des machines infestées derrières le firewall.

### 2.4.4 WEB
- **Dénie de Service (DDOS)** : C'est une attaque par déni de service qui à pour but de rendre indisponible un service en noyant la cible de requêtes.
- **Accès au service en tant que root** : Si un utilisateur malveillant parvient à accéder au server NGINX en tant que root, il a la capacité de compromettre l'intégrité et la disponibilité du service web complet.
- **Attaque par injection** : Cela consiste à injecter du code malveillant dans les champs de saisie des formulaires ou les paramètres d'URL d'une application web.
- **Faille cryptographique** : Si nos site web utilise des protocoles de cryptage faibles, cela peut rendre les communications vulnérables à l'interception.
- **Altération et violation des données** : Si les données stockées sur le serveur web sont compromises, cela peut conduire à la divulgation non autorisée d'informations sensibles.
- **Injection SQL** : L'injection SQL est une technique utilisée pour exploiter les vulnérabilités des applications web.

### 2.4.5 MAIL
- **Dénie de Service (DDOS)** : C'est une attaque par déni de service qui à pour but de rendre indisponible un service en noyant la cible de requêtes.
- **Accès au service en tant que root** : Si un utilisateur malveillant parvient à accéder au service MAIL en tant que root, il a la capacité de compromettre l'intégrité et la disponibilité du système de MAIL.
- **Faille de confidentialité** : Une faille pareil dans le service de messagerie peut permettre à un attaquant d'accéder, de lire ou de modifier des e-mails sensibles.
- **Mail Bombing** : Reprend le principe du DDOS. Un destinataire est bombarder de mails indésirables qui sature la boite mail de ce dernier et lui empêche de pouvoir s'y connecter, entre temps, elle permet aussi d'atteindre les fournisseurs d'accès et serveur de messageries eux-mêmes ralentissant leur traitement des données.

### 2.4.6 Autre

   - Les vulnérabilités « zero-day » sont des cas spéciales car ces derniers sont des failles de système et logiciel passé inaperçu dont aucun correctif ou défense n'a été mise en place pour le trouver, des failles qui sont même méconnues du fabricant et nécessite une approche plus complexe. Voici un lien vers une explication plus précise de ce problème : https://www.ibm.com/fr-fr/topics/zero-day

# 3. Analyse des risque 

## 3.1 VPS

| Menace                     | Probabilité | Impact | Estimation du risque | Contre-mesure              |
|:--------------------------:|:-----------:|:------:|:--------------------:|:--------------------------:|
| Dénie de Service (DDOS)    | Fort        | Fort   | Elevé                | DRP (5.)                   |
| Brutforce                  | Fort        | Fort   | Elevé                | FAIL2BAN                   |
| intégrité des hotes        | Faible      | Fort   | Elevé                | Fire-Wall, clée RSA, changement port SSH désactivation du root et création d'utilisateurs à faible privilèges |
| Tunnelling                  | Faible        | Fort   | Elevé                | Fire-Wall OVH                   |





## 3.2 DNS

| Menace                     | Probabilité | Impact | Estimation du risque | Contre-mesure              |
|:--------------------------:|:-----------:|:------:|:--------------------:|:--------------------------:|
| Accès au service en tant que root      | Moyenne     | Fort   | Elevé  | gestion des accès grâce à la sécurisation du vps |
| ID spoofing                | Faible      | Fort   | Moyen                | DNSSEC                     |
| Cache Poisoning            | Faible      | Fort   | Moyen                | DNSSEC                     |
| Dénie de Service (DDOS)    | Moyenne     | Fort   | Elevé                | DRP (5.)                   |

## 3.3 WEB

| Menace                                 | Probabilité | Impact | Estimation du risque | Contre-mesure                                            |
|:--------------------------------------:|:-----------:|--------|:--------------------:|:--------------------------------------------------------:|
| Dénie de Service (DDOS)                | Moyenne     | Fort   | Elevé                | DRP (5.)                                                 |
| Accès au service en tant que root      | faible      | Fort   | Moyen                | Isolation du service et filtrage d'accès et gestion des accès grâce à la sécurisation du vps |
| Attaque par injection                  | Faible      | Fort   | Moyen                | Sécurisation des champs inputs et requête paramètre      |
| faille cryptographique                 | Moyen       | Moyen  | Moyen                | Mise en place de https                                   |
| Altération et violation des données    | Moyen       | Moyen  | Moyen                |Isolation de l'accès à la base de données et limitation des privilèges de l'utilisateur|
| Injection SQL                          | Fort        | Faible (pas de données sensibles)| Moyen | Utilisation de requêtes paramétrées et contrôles d'entrée |


## 3.4 MAIL

| Menace                                 | Probabilité | Impact | Estimation du risque | Contre-mesure                                             |
|:--------------------------------------:|:-----------:|:------:|:--------------------:|:---------------------------------------------------------:|
| Dénie de Service (DDOS)                | Moyenne     | Fort   | Elevé                |DRP (5.)                                                   |
| Accès au service en tant que root      | Moyenne     | Fort   | Elevé                | gestion des accès grâce à la sécurisation du vps          |
| Faille de confidentialité              | Moyenne     | Moyen  | Moyen                | Mise en place de TLS pour SMTP et IMAP                    |                                          |
| Intégrité des données                  | Haute       | Fort   | Elevé                | TLS, signature DKIM, et SPF (mécanisme de ad-hoc)                               |
| Spam / Mail bombing                                  | Haute       | Fort   | Très élevé           | DMARC et SpamAssassin                                     |

# 4.Contre-mesures 

## 4.1 Personnes :
   * Former les utilisateurs du vps à reconnaître et à réagir aux risques les plus critiques, tels que la perte physique du VPS et les vulnérabilités du serveur de messagerie, en insistant sur les procédures d'urgence et les meilleures pratiques de sécurité.

* Prévoir des listes de contrôles et de permissions pour tous membres ayant accès à l'infrastructure, un moyen efficace de controller des potentielles problèmes internes.

* S'assurer de disposer d'un agenda et d'un historique/logs aux niveau du VPS et mêmes des centenaires.

## 4.2 Éléments physiques :
* faire en sorte que l'endroit où est hébergé les vps soit un lieu sécurisé tel que chez OVH où est logé nos servers actuellemnt.

* Se doter d'un VPS avec les composants les plus modernes possibles.

## 4.3 Éléments informatiques :

### VPS :

   - Configuration d'un pare-feu grâce à ´ufw´ est la première étape permettant de garantir le contrôle d'accès des vps
   - Désactivation du mot de passe pour se connecter et mise en place de l'authentification par clé RSA  pour SSH permet lui aussi de garantir le contrôle d'accès aux vps
   - `Fail2Ban` a été installé comme mesure de prévention des attaques par brute force
   - Nous avons changé le port par défaut de connection avec `SSH` pour éviter d'être bombarder par les tentative de connection
   - L'utilisateur root a été désactivé et de nouveaux utilisateurs ont été créés à plus faible privilèges pour garantir la sécurité des service en cas d'intrusion dans les vps.

### DNS :

   - Mise en place du `DNSSEC` (cryptographie asymétrique) pour renforcer la sécurité des résolutions DNS. Cela protège directement de l' `ID Spoofing` et du `Cache Poisoning`

### NGINX :  

   - Toutes les requêtes sur le port 80 sont redirigées vers le port 443 pour garantir la sécurisation des communications via HTTPS
   - Le site web est certifié HTTPS grâce à `Let's Encrypt`, certifiant également le nom de domaine.

### MARIADB :
   
   - un sous-réseau distinct a été créé pour que seul le serveur PHP puisse accéder à la base de données (cela permet l'isolation des service), empêchant ainsi Nginx d'y accéder directement à la base de données, protégeant des potentiel injections SQL
   - Le php permet de se connecter non pas au root, mais seulement à un utilisateur qui n'a les droit que pour lire la base de donnée, assurant la sécurité des données
   - Mise en place d'une backup de la base de donnée en cas de perte de données massive

### MAIL : 

   - Pour le serveur de messagerie, `SpamAssassin` a été activé pour éviter tout type de spam
   - Let's Encrypt a été configuré dans le fichier .env	pour permettant donc d'utiliser le protocole de cryptographie asymétrique `TLS ` pour `IMAP` et `SMTP`
   - Les signatures `DKIM` ont été mise place permettant de garantir l'intégrité de données et l'authentification du domaine d'envoie
   - Implémentation de `SPF` qui est une autre façon d'authentifier le domaine d'envoie pour éviter d'être black-lister par d'autre serveur mail
   - `DMARC ` à été intégrer dans le DNS pour publier notre politique de gestion des mail
   - Mise en place des logs pour le server

# 5. Maintenance à long terme :

  - Mise en place de mise à jour régulière

 - Mise en place d'un CDN ou d'un service anti-DDoS tel que Cloudflare

  - Revoir régulièrement les politiques de sécurité
  
  - Vérifier que le renouvellement des certificats par let's Encrypte ce fait bien régulièrement

### Disaster Recovery Plan (DRP) grâce à de la high availability et high scalability:

  * mise en place redondance des infrastructures
  * mise en place du load balancing
  * Tester tout les 3 mois environ le `DRP`
  * Revue du DRP en cas d'attaque.
