# Mail

## Commande pour gérer les utilisateurs

* `docker exec -it mail setup email add user@l1-2_7.ephec-ti.be` création d'un utilisateur
* `docker exec -it mail setup alias add postmaster@l1-7.ephec-ti.be user@l1-7.ephec-ti.be` rajout d'un alias sur un utilisateur

## Sécurisation mail

* activé dans le fichier mailserver.env `SpamAssassin` en mettant la valeur de `ENABLE_SPAMASSASSIN` à 1
* `docker exec -it mail setup config dkim` génération d'une paire de clés pour la signature `DKIM`, ne pas oublier de rajouter dans le fichier de zone la clé publique généré dans le fichier mail.txt dans `/docker-data/dms/config/opendkim/la_zone/`
* `example.com. IN TXT "v=spf1 mx -all"` rajouter cette ligne dans le fichier de zone pour `SPF`
* `_dmarc.l1-1.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; rua=mailto:user@l1-7.ephec-ti.be; ruf=mailto:user@l1-7.ephec-ti.be; sp=none; ri=86400"` ne pas oublié de rajouté cette ligne dans le fichier de zone pour le `DMARC`

## Testing

* `https://mxtoolbox.com/` pour tester le MX de votre fichier de zone et le DMARC
* `https://dkimvalidator.com/` pour tester 'DKIM'
* `thunderbird (logiciel)` pour vérifier si le server mail fonctionne, si vos comptes utilisateurs sont opérationnelles et si l'échange de mail fonctionne bien avec tout le monde (si vous voulez rester en ligne de commande utiliser `mutt` ou `telnet`)

