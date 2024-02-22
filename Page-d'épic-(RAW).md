## Gestionnaire de joueurs
### Informations
Rédiger par : Ciamala Kombe Greg

Rajouter le : 22/02/2024

### Description
Le client aimerait avoir un outil pour facilité la gestion des joueurs (et autres) du club, on parle ici par exemple d'un accès à toutes informations qui aurait une importance pour le club. On doit pouvoir modifier, afficher et planifier les cadres lié aux joueurs ainsi qu'attribuer des status en fonction des circonstances.

### User stories
`Tableau d'affichage`
> En tant que client, j'aimerai pouvoir afficher dans un tableau la liste des joueurs du club, l'entraineur ainsi que leurs status afin de pouvoir rapidement m'informer sur eux.

```
1. Afficher un tableaux avec la liste des joueurs + entraineur.
2. Trier le tableau sur chaque colonnes
3. Pouvoir interagir (clique) avec les profils
```

`Informations visé d'un joueur`
> En tant que client, j'aimerai pouvoir afficher toutes les informations lié aux joueurs en cliquant sur son profil dans la liste d'affichage afin de pouvoir analysé ses données plus en profondeurs.

```
1. Afficher des informations physiologiques
2. Afficher différentes statistiques lié aux postes, prestations,...
3. Afficher statistiques sur plusieurs formes (texte, graphe, etc.)
4. Pouvoir filtrer les statistiques (sur une période, dans quel championnat, etc.)
5. Afficher les données général du joueurs (Adresse, téléphone, mail, nationalité, etc.)
```

`Tests physiologiques`
> En tant que client, j'aimerai pouvoir rajouter des joueurs aux gestionnaires via à des tests physiologiques.

```
1. Lancer des tests physiologiques
2. Rajouter les informations général du joueur qui passe les tests
3. Mécanisme pour tester les capacités physiques du joueurs
4. Pouvoir indiquer des données supplémentaire sur les demandes du joueurs (salaires, postes de jeu, Régime alimentaire, etc.)
```

`Tableau d'attente`
> En tant que client, j'aimerai avoir sur le côté, un tableau similaire avec l'affichage mais ce dernier ne sert qu'à retirer ou accepter les joueurs ayant passer les tests physiologiques.

```
1. Afficher la liste des joueurs ayant passer les tests physiologiques (voir US ci-dessus)
2. Pouvoir refuser les tests et retirer le passage du joueur de la liste
3. Pouvoir accepter les tests et ainsi rajouter le joueur à la liste d'affichage principale
```

`Informations à modifier`
> En tant que client, j'aimerai pouvoir modifié les données lié aux joueurs (et autres si nécessaires).

```
1. Modifier toutes informations physiologique (âge, poids, tailles, etc.)
2. Modifier toutes informations statistiques (Buts par match, passes total, nombre de match joué, postes, etc.)
3. Pouvoir retirer un joueur de la liste d'affichage (Remit dans attente ou effacer complètement)
4. Modifier le status du joueur (voir les status ci-dessous)
5. Un système de confirmation pour toute actions (modifications ou suppressions)
```

|Status|Description|
|:-----|:---------:|
|Disponible|Prêt à jouer les matchs|
|Indisponible|Aucune interactions possible pour le moments|
|Blessé|Blessures présentes, restrictions sur les matchs pouvant être jouer en fonction du type de blessure|
|Révision|Tests nécessaires ou en cours, on peut le définir comme disponible si nécessaire|
|En prêt|Joueur non-présent dans le cadre du club pour le moment|

`Informations des joueurs`
> En tant que client, j'aimerai pouvoir modifié les données lié aux joueurs (et autres si nécessaires) via l'interface des profils.

```
1. Modifier toutes informations physiologique (âge, poids, tailles, etc.)
2. Modifier toutes informations statistiques (Buts par match, passes total, nombre de match joué, postes, etc.)
3. Modifier le status du joueur (voir les status ci-dessous)
```