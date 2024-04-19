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

### 2.2 **Configurations de sécurité :**

   - Pour la base de données, un sous-réseau distinct a été créé pour que seul le serveur PHP puisse y accéder, empêchant ainsi Nginx d'y accéder directement. De plus, l'utilisateur root de la base de données est désactivé, et le nouvel utilisateur woodytoys n'a accès à la base de données qu'en lecture seule.
   
   - Pour la partie web, toutes les requêtes sur le port 80 sont redirigées vers le port 443 pour garantir une connexion sécurisée via HTTPS. Le site web est certifié HTTPS grâce à Let's Encrypt, certifiant également le nom de domaine.
   
   - Pour le serveur DNS, DNSSEC (cryptographie asymétrique) a été mis en place pour renforcer la sécurité des résolutions DNS.
   
   - Pour le VPS, un pare-feu a été configuré, le mot de passe pour se connecter a été désactivé, Fail2Ban a été installé comme mesure de prévention des attaques par force brute, et l'authentification par clé RSA a été mise en place pour SSH. De plus, l'utilisateur root a été désactivé et de nouveaux utilisateurs ont été créés.
   
   - Pour le serveur de messagerie, SpamAssassin a été activé, Let's Encrypt a été configuré dans le fichier .env, et des signatures DKIM, SPF et DMARC ont été mises en place dans le DNS. Des journaux ont été activés pour tous les services.


### 2.3 **Derniers rapports de sécurité des images :**

   - Nginx: [Rapport de sécurité](https://snyk.io/test/docker/nginx)
   - Serveur de messagerie: [Rapport de sécurité](https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/)
   - PHP: [Rapport de sécurité](https://snyk.io/test/docker/php)
   - MariaDB: [Rapport de sécurité](https://snyk.io/test/docker/mariadb)


## 2.4 **Potentielle faille de sécurité dans l'infrastructure :**

  - Premièrement, dû au faite que nous utilisons un serveur privée distant pour l’infrastructure, tous problèmes revenant du physique relève de OVH. Cela nous rend dépend du matériel, de l’état physique, du milieu météorologique et de la configuration apporté par le service OVH sur notre serveur.

Le serveur utilisé, étant externe, rend le communication dépendant d’internet. On pourrait se retrouver dans des cas concrets de panne :
 * Réseau
 * Matériel
 * Electrique


  - Pour l’instant, notre vps est bien protégé mais il y a encore à plusieurs éléments. Il peu être victime faire DDOS par exemple (Déni de service), par exemple et dans ce cas toute l’infrastructure chuterais. Comme tout ne tiens que sur un vps, en cas de problème chez ovh tout pourrait être perdu en une fois.

   - Ensuite, si par erreurs nous laissons des failles dans notre page web permettant par exemple à quelqu’un d’injecter du code malicieux il pourrait récupérer des données sensibles d’utilisateurs par exemple en récupérant les cookies.

   - Un autre potentiel problème c’est qu’il n’y a aucun cryptage des données se trouvant dans Mariadb ne permettant pas de protéger les datas en case de voles. De Plus, les mots de passe et noms d'utilisateur pour la base de données sont malheureusement en clair dans le fichier .env, ce qui représente un risque de sécurité.

   - On peut aussi cité menaces typiques d'un DNS c'est à dire l'ID spoofing, le DDOS, le cache poisoning et le tunneling DNS.

   - De même que pour le serveur mail, qui peut être utilisé pour du Spam, Phishing, Spoofing, et pourrait être lui aussi victime de DDOS

# 3. **Analyse des risque :**

| \# | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
|:--:|:------:|:-----------:|:------:|:-------------------:|:-------------:|
| 1  | Perte physique du VPS | Faible | Élevé | Élevé | Redondance du VPS dans d'autres lieux |
| 2  | Vulnérabilités du serveur de messagerie | Moyenne | Élevé | Élevé | Mises à jour régulières et surveillance de la sécurité |
| 3  | Attaques DDoS sur le serveur Web | Faible | Moyen | Moyen | Mise en place d'un CDN ou d'un service anti-DDoS tel que Cloudflare |
| 4  | Attaques par injection SQL sur la base de données | Moyenne | Faible (pas de données sensibles) | Moyen | Utilisation de requêtes paramétrées et contrôles d'entrée |
| 5  | Vulnérabilités du logiciel Nginx | Faible | Élevé | Moyen | Mises à jour régulières et surveillance de la sécurité |
| 6  | Vulnérabilités du serveur DNS | Faible | Élevé | Moyen | Mises à jour régulières et configuration sécurisée |
| 7  | Mail Spoofing (faux email) | Moyenne | Élevé | Élevé | Mise en place de SPF, DKIM et DMARC |

### 4.Contre-mesures :

#4.1 **Personnes :**
   - Former les utilisateurs  du vps à reconnaître et à réagir aux risques les plus critiques, tels que la perte physique du VPS et les vulnérabilités du serveur de messagerie, en insistant sur les procédures d'urgence et les meilleures pratiques de sécurité.

#4.2 **Éléments physiques :**
   - faire en sorte que l'endroit ou est hébergé le vps soit un lieu sécurisé tel que chez OVH où est logé notre server.

#4.3 **Éléments informatiques :**
   - Pour contrer les attaques par injection SQL sur la base de données, désactiver l'utilisateur root et mettre en place un système d'utilisateurs avec des privilèges strictes.
   - En réponse aux attaques DDoS sur le serveur Web, investir dans un service anti-DDoS ou un CDN pour atténuer les attaques et maintenir la disponibilité des services.
   - Pour contrer les vulnérabilités du logiciel Nginx, mettre en place des processus de mise à jour réguliers et surveiller activement la sécurité du logiciel.
   - Pour contrer les vulnérabilités du serveur DNS, maintenir une politique stricte de mise à jour du logiciel et configurer le DNS de manière sécurisée pour éviter les attaques telles que le cache poisoning et l'id spoofing.
   - Pour contrer le mail spoofing et le détournement du serveur de messagerie, instaurer des mécanismes de protection tels que SPF, DKIM et DMARC, et surveiller régulièrement les activités suspectes sur le serveur de messagerie grâce au logs.
   - Les vulnérabilités « zero-day » ne peuvent pas être mis d’écart pour certain logiciel et services installé, voir le système d’exploitation même. Vous pouvez trouver ici une présentation général de ce qu’est une faille « zero-day » : https://www.hpe.com/be/fr/what-is/zero-day-vulnerability.html

### 5. Amélioration continue :

5.1 **Veille technologique :**
   - faire des recherches régulière sur les potentielles nouvelles menaces et les vulnérabilités découvertes dans les logiciels et les systèmes utilisés.
   - Suivre les nouveaux patch de sécurité et les recommandations des fournisseurs de logiciels pour appliquer rapidement les mises à jour nécessaires et en cas de problème aller sur des forum de la communauté pour demandé de l'aide.

5.2 **Analyse du fonctionnement quotidien :**
   - Surveiller régulièrement que toute l'infrastructure est opérationnelle, y compris les logs, les alertes de sécurité et les performances du réseau.
   - Analyser les incidents de sécurité qui ont lieu dans le monde pour identifier les tendances, les faiblesses et les lacunes dans les contre-mesures existantes.

5.4 **Adaptation des processus et contre-mesures :**
   - Revoir régulièrement les politiques de sécurité, les procédures et ce que vous avez lors des derniers incidents.
   - Mettre à jour les configurations de sécurité et les règles de pare-feu.
   - Effectuer des pentestes régulièrement.