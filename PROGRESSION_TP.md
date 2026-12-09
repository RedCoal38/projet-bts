# Progression des TP — BTS SIO SLAM

Ce document permet de retrouver les **consignes des travaux pratiques** et les **versions successives du code de référence** de l'application PHP.

Le fichier `README.md` présente le projet lui-même. Le présent document est consacré au suivi pédagogique des TP.

## Où trouver les consignes ?

Les documents distribués en cours sont regroupés dans le répertoire **[TP_consigne](./TP_consigne/)**.

Chaque étudiant applique les consignes à **son propre projet**. Le projet de médiathèque de ce dépôt constitue un exemple de référence.

## Correspondance entre TP et versions du code

| Version | Étape | Notions abordées | Code de référence |
|---|---|---|---|
| `v0.1.0` | TP 1 — Initialisation | Première structure du projet et démarrage du code PHP | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.1.0) |
| `v0.1.1` | TP 1 — Premières pages | Pages `index.php` et `listLivres.php`, en-tête et pied de page réutilisables, premières données de catalogue et feuille CSS | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.1.1) |
| `v0.2.0` | TP 2 | Fonctions PHP, recherche par identifiant et fiche détaillée | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.2.0) |
| `v0.3.1` | TP 3 — Partie 1 | Création d'une classe `Livre`, objets et propriétés publiques | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.3.1) |
| `v0.3.2` | TP 3 — Partie 2 | Encapsulation, propriétés privées, getters, setters et constructeur | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.3.2) |
| `v0.3.3` | TP 3 — Partie 3 | Intégration des objets dans le projet existant | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.3.3) |
| `v0.4.1` | TP 4 — Partie 1 | Configuration de la connexion MariaDB : fichier `.gitignore`, modèle `database.example.php`, paramètres locaux et fonction `creerConnexion()` avec PDO | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.4.1) |
| `v0.4.2` | TP 4 — Partie 2 | Premières lectures de la table `livre` : `query()`, `fetchAll(PDO::FETCH_ASSOC)`, tableaux associatifs et test de récupération | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.4.2) |
| `v0.4.3` | TP 4 — Partie 3 | Transformation des résultats PDO en objets `Livre`, recherche par identifiant avec `prepare()` et `execute()`, alimentation du catalogue et de la fiche détaillée depuis MariaDB | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.4.3) |
| `v0.5.1` | TP 5 — Partie 1 | Jointures entre les tables, récupération des informations liées, `LEFT JOIN`, `GROUP_CONCAT()` (MariaDB/MySQL) et enrichissement des objets `Livre` | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.5.1) |
| `v0.5.2` | TP 5 — Partie 2 | Formulaire de recherche avec `GET`, filtrage par titre avec `LIKE`, requête préparée PDO, conservation du critère saisi et gestion de l'absence de résultats | [Voir le code](https://github.com/RedCoal38/projet-bts/tree/v0.5.2) |

> Les versions suivantes seront ajoutées à mesure de l’avancement des TP. Les tags `v0.1.0` et `v0.1.1` correspondent à deux états successifs du TP 1 : initialisation, puis réalisation des premières pages. Les tags sont créés et gérés par l’enseignant pour repérer les états du code de référence ; les étudiants n’ont pas à en créer.

### Ancienne expérimentation hors progression : `v0.5.3`

Le tag [`v0.5.3`](https://github.com/RedCoal38/projet-bts/tree/v0.5.3) conserve une **première implémentation de la recherche multicritère avec PDO**, réalisée après `v0.5.2`. Cette étape a été retirée de la progression du TP 5 : le commit correspondant a été annulé sur `main` avec `git revert`, sans réécriture de l’historique. Elle reste consultable dans le tag historique et sur la branche [`archive/tp5-recherche-pdo`](https://github.com/RedCoal38/projet-bts/tree/archive/tp5-recherche-pdo). **Les étudiants ne doivent pas réaliser cette ancienne étape.**

### Suite prévue — TP 6

Introduction à **Composer** et au **Query Builder de Doctrine DBAL**, puis développement d’une recherche multicritère adaptée à chaque projet, en partant de la recherche simple du TP 5. Les versions Git correspondantes seront ajoutées lorsqu’elles existeront.

## Comment consulter une version ?

**Depuis GitHub :** cliquer sur « Voir le code » dans le tableau pour afficher les fichiers à cette étape. Il est également possible de consulter la page des [tags](https://github.com/RedCoal38/projet-bts/tags) ou celle des [Releases](https://github.com/RedCoal38/projet-bts/releases) lorsqu'elles sont publiées.

**Pour l’enseignant, depuis un dépôt Git local :** après avoir enregistré son travail, il est possible de consulter une version du code de référence avec :

```bash
git fetch --tags
git switch --detach v0.3.2
```

Pour revenir à la branche de travail :

```bash
git switch main
```

**Attention :** la commande `git switch --detach` sert uniquement ici à examiner une ancienne version du dépôt de référence. Les étudiants réalisent leurs commits et synchronisations dans VSCodium, sans gérer les tags pédagogiques.

## À retenir

- Les **consignes** expliquent ce qu'il faut réaliser : elles se trouvent dans `TP_consigne/`.
- Les **tags**, gérés par l’enseignant, repèrent le code de référence à la fin d'une étape donnée.
- Les **Releases** peuvent fournir une présentation plus détaillée de chaque version.
- Le code de référence sert d'exemple : il ne remplace pas le travail de conception et de développement de chaque étudiant.
