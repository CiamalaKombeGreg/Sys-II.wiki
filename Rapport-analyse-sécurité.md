# 1. **Identification des biens à protéger :**

![safe](https://github.com/CiamalaKombeGreg/Sys-II/assets/115943634/30539714-c670-46f2-948c-7613143a5cff)

### 1.1 **Serveur VPS** :

Le serveur VPS constitue l'infrastructure principale hébergeant tous les conteneurs Docker. Il est impératif de garantir sa sécurité contre tout accès non autorisé.

### 1.2 **Conteneurs Docker :**

Chaque conteneur Docker représente un bien à protéger :
- **Nginx :** Serveur Web hébergeant des sites web.
- **Serveur DNS :** Assurant la résolution DNS pour l'infrastructure.
- **Serveur de messagerie :** Gérant les e-mails pour le domaine.
- **Base de données (DB) :** Stockant des données sensibles.
- **Serveur PHP :** Exécutant des applications web dynamiques.

### 1.3 **Données :**

Les données stockées dans la base de données ainsi que les e-mails et les informations de configuration du serveur de messagerie sont des biens critiques à protéger.

### 1.4 **Réseaux Docker :**

Les réseaux Docker, comme ceux séparant Nginx, PHP et la base de données, doivent être sécurisés pour limiter l'accès non autorisé entre les conteneurs. Il en advient de positionner la base de donner dans une zone réseau non-accessible par le public, certains serveurs devront pour leur cas être positionner dans une DMZ (Zone démilitarisé).

# 2. **Vulnérabilités et menaces**

### 2.1 **Versions des logiciels :**

Les images utilisées pour les conteneurs sont toutes les dernières versions disponibles, ce qui est en soi une bonne pratique de sécurité. Cependant, il est important de notifier que l'image du serveur DNS n'est pas la dernière disponible, ce qui peut présenter des risques de sécurité.

### 2.3 **Derniers rapports de sécurité des images :**

   - Nginx: [Rapport de sécurité](https://snyk.io/test/docker/nginx)
   - Serveur de messagerie: [Rapport de sécurité](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/)
   - PHP: [Rapport de sécurité](https://snyk.io/test/docker/php)
   - MariaDB: [Rapport de sécurité](https://snyk.io/test/docker/mariadb)


### 2.4 **Potentielle faille de sécurité dans l'infrastructure :**

  - Premièrement, dû au faite que nous utilisons un serveur privée distant pour l’infrastructure, tous problèmes revenant du physique relève de OVH. Cela nous rend dépend du matériel, de l’état physique, du milieu météorologique et de la configuration apporté par le service OVH sur notre serveur.

Le serveur utilisé, étant externe, rend le communication dépendant d’internet. On pourrait se retrouver dans des cas concrets de panne :
 * Réseau
 * Matériel
 * Electrique


  - Pour l’instant, notre vps est bien protégé mais il y a encore à plusieurs éléments. Il peu être victime faire DDOS par exemple (Déni de service) et dans ce cas toute l’infrastructure chuterais. Comme tout ne tiens que sur un vps pour l'instant, en cas de problème chez ovh tout pourrait être perdu en une fois.

   - Ensuite, si par erreurs nous laissons des failles dans notre page web permettant par exemple à quelqu’un d’injecter du code malicieux il pourrait récupérer des données sensibles d’utilisateurs par exemple en récupérant les cookies.

   - Un autre potentiel problème c’est qu’il n’y a aucun cryptage des données se trouvant dans Mariadb ne permettant pas de protéger les datas en case de voles. De Plus, les mots de passe et noms d'utilisateur pour la base de données sont malheureusement en clair dans le fichier .env, ce qui représente un risque de sécurité.

   - On peut aussi cité menaces typiques d'un DNS c'est à dire l'ID spoofing, le DDOS, le cache poisoning et le tunneling DNS.

   - De même que pour le serveur mail, qui peut être utilisé pour du Spam, Phishing, Spoofing, et pourrait être lui aussi victime de DDOS

   -Les vulnérabilités « zero-day » ne peuvent pas être mis à l’écart pour certain logiciel et services installé, voir mêm pour le système d’exploitation. Vous pouvez trouver ici une présentation général de ce qu’est une faille « zero-day » : https://www.hpe.com/be/fr/what-is/zero-day-vulnerability.html

# 3. **Analyse des risque :**

### 3.2 VPS

| Menace                     | Probabilité | Impact | Estimation du risque | Contre-mesure              |
|:--------------------------:|:-----------:|:------:|:--------------------:|:--------------------------:|
| Dénie de Service (DDOS)    | Fort        | Fort   | Elevé                | RDP (5.)                   |
| Brutforce                  | Fort        | Fort   | Elevé                | FAIL2BAN                   |
| intégrité des hotes        | Faible      | Fort   | Elevé                | Fire-Wall, clée RSA, changement port SSH désactivation du root et création d'utilisateurs à faible privilèges |





### 3.2 DNS

| Menace                     | Probabilité | Impact | Estimation du risque | Contre-mesure              |
|:--------------------------:|:-----------:|:------:|:--------------------:|:--------------------------:|
| Accès au service en tant que root      | Moyenne     | Fort   | Elevé  | gestion des accès grâce à la sécurisation du vps |
| ID spoofing                | Faible      | Fort   | Moyen                | DNSSEC                     |
| Cache Poisoning            | Faible      | Fort   | Moyen                | DNSSEC                     |
| Dénie de Service (DDOS)    | Moyenne     | Fort   | Elevé                | RDP (5.)                   |

### 3.3 WEB

| Menace                                 | Probabilité | Impact | Estimation du risque | Contre-mesure                                            |
|:--------------------------------------:|:-----------:|--------|:--------------------:|:--------------------------------------------------------:|
| Dénie de Service (DDOS)                | Moyenne     | Fort   | Elevé                | RDP (5.)                                                 |
| Accès au service en tant que root      | faible      | Fort   | Moyen                | Isolation du service et filtrage d'accès et gestion des accès grâce à la sécurisation du vps |
| Attaque par injection                  | Faible      | Fort   | Moyen                | Sécurisation des champs inputs et requête paramètre      |
| faille cryptographique                 | Moyen       | Moyen  | Moyen                | Mise en place de https                                   |
| Altération et violation des données    | Moyen       | Moyen  | Moyen                |Isolation de l'accès à la base de données et limitation des privilèges de l'utilisateur|
| Injection SQL                          | Fort        | Faible (pas de données sensibles)| Moyen | Utilisation de requêtes paramétrées et contrôles d'entrée |


### 3.4 MAIL

| Menace                                 | Probabilité | Impact | Estimation du risque | Contre-mesure                                             |
|:--------------------------------------:|:-----------:|:------:|:--------------------:|:---------------------------------------------------------:|
| Dénie de Service (DDOS)                | Moyenne     | Fort   | Elevé                |RDP (5.)                                                   |
| Accès au service en tant que root      | Moyenne     | Fort   | Elevé                | gestion des accès grâce à la sécurisation du vps          |
| Faille de confidentialité              | Moyenne     | Moyen  | Moyen                | Mise en place de TLS pour SMTP et IMAP                    |                                          |
| Intégrité des données                  | Haute       | Fort   | Elevé                | TLS, signature DKIM, et SPF                               |
| Spam                                   | Haute       | Fort   | Très élevé           | DMARC et SpamAssassin                                     |

# 4.Contre-mesures :

### 4.1 **Personnes :**
   - Former les utilisateurs du vps à reconnaître et à réagir aux risques les plus critiques, tels que la perte physique du VPS et les vulnérabilités du serveur de messagerie, en insistant sur les procédures d'urgence et les meilleures pratiques de sécurité.

### 4.2 **Éléments physiques :**
   - faire en sorte que l'endroit où est hébergé les vps soit un lieu sécurisé tel que chez OVH où est logé nos servers actuellemnt.

### 4.3 **Éléments informatiques :**

**VPS :**

   - Configuration d'un pare-feu grâce à ´ufw´ est la première étape permettant de garantir le contrôle d'accès des vps
   - Désactivation du mot de passe pour se connecter et mise en place de l'authentification par clé RSA  pour SSH permet lui aussi de garantir le contrôle d'accès aux vps
   - Fail2Ban a été installé comme mesure de prévention des attaques par force brute
   - Nous avons changé le port par défaut de connection avec ssh pour éviter d'être trop spamer par les tentative de connection
   - L'utilisateur root a été désactivé et de nouveaux utilisateurs ont été créés à plus faible privilèges pour garantir la sécurité des service en cas d'intrusion dans les vps.

**DNS :**

   - Mise en place du DNSSEC (cryptographie asymétrique) pour renforcer la sécurité des résolutions DNS. Cela protège directement de l' `ID Spoofing` et du `Cache Poisoning`

**NGINX :**   

   - Toutes les requêtes sur le port 80 sont redirigées vers le port 443 pour garantirLa sécurisation des communications via HTTPS
   - Le site web est certifié HTTPS grâce à Let's Encrypt, certifiant également le nom de domaine.

**MARIADB :** 
   
   - un sous-réseau distinct a été créé pour que seul le serveur PHP puisse accéder à la base de données (cela permet l'isolation des service), empêchant ainsi Nginx d'y accéder directement à la base de données, protégeant des potentiel injections SQL
   - Le php permet de se connecter non pas au root, mais seulement à un utilisateur qui n'a les droit que pour lire la base de donnée, assurant la sécurité des données
   - Mise en place d'une backup de la base de donnée en cas de perte de données massive

**MAIL :** 

   - Pour le serveur de messagerie, SpamAssassin a été activé pour éviter tout type de spam
   - Let's Encrypt a été configuré dans le fichier .env	pour permettant donc d'utiliser le protocole de cryptographie asymétrique TLS pour IMAP et SMTP
   - Les signatures DKIM ont été mise place permettant de garantir l'intégrité de données et l'authentification du domaine d'envoie
   - Implémentation de SPF qui est une autre façon d'authentifier le domaine d'envoie pour éviter d'être black-lister par d'autre serveur mail
   - DMARC à été intégrer dans le DNS pour publier notre politique de gestion des mail
   - Mise en place des logs pour le server

# 5. Maintenance à long terme :

  - Mise en place de mise à jour régulière

 - Mise en place d'un CDN ou d'un service anti-DDoS tel que Cloudflare

  - Revoir régulièrement les politiques de sécurité
  
  - Vérifier que le renouvellement des certificats par let's Encrypte ce fait bien régulièrement

### Disaster Recovery Plan (RDP) grâce à de la high availability et high scalability:

  * mise en place redondance des infrastructures
  * mise en place du load balancing

  - Tester tout les 3 mois environ le DRP 




