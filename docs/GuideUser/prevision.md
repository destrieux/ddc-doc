# Prévision du nombre d'inscriptions nécéssaires
Le décret du 27 avril 2022 a induit une augmentation massive du nombre de don, exposant les établissements à un nombre très élevé de corps dans les années qui viennent.

La page **Prévision des dons du corps** estime combien de corps le laboratoire recevra dans les années à venir, et combien d'inscriptions il faut enregistrer chaque année pour atteindre un objectif de corps reçus par an.

Le calcul repose uniquement sur les données de la base : années d'inscription, âge à l'inscription, sexe, décès, annulations. Il est refait à chaque affichage de la page, donc tient compte des dernières saisies.

## Accès

- Menu **Rapports › Prévision des dons du corps**, ou l'adresse `civicrm/don-corps/prevision`.
- Permission requise : *access CiviCRM*. Le réglage du centre du labo demande en plus *administer CiviCRM*.

## Réglage du centre d'accueil des corps

La prévision porte sur le centre choisi dans le formulaire **Centre du labo de cette base**. Le choix est enregistré dans le paramètre `don_corps_centre_labo`. On peut aussi le fixer en ligne de commande :

```
cv setting:set don_corps_centre_labo=<nom de l'option>
```

Si le paramètre est laissé sur **Automatique**, la page retient le centre qui compte le plus de donateurs dans la base.

Les donateurs d'autres centres présents dans la base sont ceux dont le corps a été reçu au labo, en raison par exemple de leur lieu de décès. Leurs corps reçus sont ajoutés à la prévision, sur la base de leur moyenne annuelle des cinq dernières années.

## Utilisation

1. Saisir l'**objectif** : le nombre de corps reçus visé par an.
2. Saisir éventuellement l'**année à partir de laquelle l'objectif doit être tenu**. Par défaut, c'est l'année en cours + 2. Les inscriptions d'une année ne produisent leurs décès que progressivement : un objectif trop proche peut demander un nombre d'inscriptions irréaliste.
3. Cliquer sur **Recalculer**.

Ces réglages peuvent aussi être passés dans l'adresse : `cible`, `debut_cible`, `annees_calage` (8 par défaut), `annee_ref` (dernière année complète) et `lissage` (0,2 par défaut).

## Lecture des résultats

**En bref**
  
  * *Rythme durable* : le nombre d'inscriptions par an qui permettra de tenir l'objectif à long terme (si la population des donneurs ne change pas);
  * *Part des nouveaux inscrits qui finissent au labo*, au bout de 10 ans, de 20 ans et sur toute la vie ;
  * *Profil des inscrits récents* : âge médian et sex ratio ;
  * *Nombre de corps reçus* prévus pour l'année en cours ;
  * *Résultat* du test du modèle.

**Courbe des corps reçus prévus**, sur environ 45 ans, avec trois hypothèses :

  * les inscriptions suivent le calendrier ;
  * les inscriptions restent fixes au rythme durable ;
  * il n'y a plus aucune nouvelle inscription.

**Courbe et tableau du calendrier** : le nombre d'inscriptions à réaliser chaque année pour rester au plus près de l'objectif. Le besoin varie d'une année sur l'autre, selon la façon dont les inscrits déjà présents vont décéder. Après une période de fortes inscriptions, le besoin baisse pendant quelques années, puis remonte quand ces inscrits ont été reçus.

**Scénarios** : les corps reçus prévus pour plusieurs nombres fixes d'inscriptions par an.

**Test du modèle** : la comparaison entre les corps reçus prévus et les corps réellement reçus sur les dernières années.

**Contrôle des données** : les dossiers écartés du calcul, et pourquoi.

>Le calendrier est une prévision, pas une consigne figée : <br>
il vaut mieux le consulter de nouveau chaque année.


## Principe du calcul

### Données utilisées

Les données sont fournies par `Civi\DonCorps\Contacts\Stats::lignes()`, avec une ligne par donateur :

| Colonne | Contenu |
|---|---|
| `annee_inscription` | Lue dans le numéro de don ; `NA` pour les donateurs d'un autre centre |
| `annee_naissance`, `age_a_inscription` | Âge au moment de l'inscription |
| `genre` | Sexe |
| `annee_deces` | Année du décès |
| `ann_annulation` | Année de l'annulation |
| `devenir` | Reçu au labo, Présumé vivant, Annulé, Présumé DCD (au-delà de 110 ans), Décédé non reçu |

Sont écartés du calcul, les donneurs :

* sans âge à l'inscription, ou avec un âge inférieur à 15 ou supérieur à 110 ans ;
* non reçus sans année de décès ;
* annulés ou décédés avant leur inscription (erreur de saisie).

Quand le sexe manque, il est choisi selon la proportion observée dans la base.

### Probabilités annuelles

Les donneurs sont répartis en *Profils*. Un profil croise trois caractéristiques, recalculées chaque année :

* l'âge atteint, par tranche de 5 ans ;
* l'ancienneté d'inscription : moins de 10 ans, 10 à 19 ans, 20 ans et plus ;
* le sexe, (utilisé uniquement pour la probabilité d'être reçu. Les annulations ne sont pas distinguées par sexe, car le sexe est souvent absent des dossiers anciens).

Pour chaque profil d'inscrit, le modèle mesure les probabilités annuelles :

* d'être **reçu au labo** ;
* de **sortir autrement** de la file active de donneurs, par une annulation ou un décès sans réception du corps.


Les probabilités sont mesurées sur les 8 dernières années complètes :

```
probabilité annuelle = événements observés dans le profil ÷ années d'exposition du profil
```

Une **année d'exposition** correspond à une personne restée inscrite et active pendant un an. On divise par ces années plutôt que par le nombre d'inscrits, parce que les inscrits ne restent pas tous inscrits le même temps :

- un inscrit récent ne compte que pour les années où il a été observé ;
- une personne annulée cesse de compter à partir de son annulation ;
- chaque année d'une même personne est rangée dans son profil du moment, ce qui permet de mesurer un taux par âge alors que tout le monde vieillit ;
- seules les années récentes comptent, donc les taux reflètent les conditions actuelles, même pour des personnes inscrites il y a longtemps.

Ces probabilités sont mesurées dans la base elle-même, et non tirées de tables de mortalité nationales. Elles intègrent donc déjà les perdus de vue, les refus et les décès loin du centre.

Le taux propre à un sexe n'est utilisé que si le profil compte au moins 300 années d'exposition. Sinon, on prend le taux femmes et hommes confondus.

### Projection

1. **Inscrits actuels.** On part des inscrits actifs au 1er janvier de l'année en cours. Chaque année, chacun est reçu au labo ou sort selon les probabilités de son profil. Les autres gagnent un an d'ancienneté. Un dossier quitte la file active à 110 ans.
2. **Nouveaux inscrits.** Ils ont le même profil d'âge et de sexe que les inscrits des quatre dernières années.
3. **Autres centres.** On ajoute la moyenne annuelle des corps reçus d'inscrits d'autres centres sur les cinq dernières années complètes.
4. **Rythme durable.** On divise l'objectif, diminué des corps d'autres centres, par la part des nouveaux inscrits qui finissent au labo.
5. **Calendrier.** On cherche les nombres d'inscriptions annuels qui gardent les corps reçus au plus près de l'objectif à partir de l'année choisie. Le calcul est un ajustement par moindres carrés. Un terme de lissage limite les variations brusques d'une année sur l'autre : plus il est grand, plus le calendrier est régulier, mais moins il colle à l'objectif. Les valeurs sont arrondies à 5 près.

### Test du modèle

Le modèle est recalé sur la première moitié de la période de mesure, puis il prédit la seconde moitié en partant des inscrits de l'époque et des inscriptions réellement enregistrées. L'écart entre corps prévus et corps reçus est affiché. Au-delà d'environ ±10 %, la prévision est à lire avec prudence.

## Limites

- **Les probabilités sont supposées stables.** La hausse de l'espérance de vie n'est pas intégrée, ce qui surestime un peu les décès lointains.
- **Le profil des nouveaux inscrits est supposé stable.** Des inscrits plus jeunes, ou une part d'hommes plus faible, augmenteraient le nombre d'inscriptions nécessaires.
- **Les annulations faites par vagues faussent le taux de sortie.** Un nettoyage administratif du fichier change le taux mesuré si la vague tombe dans la période de mesure.
- **La qualité de la prévision dépend de celle des données** : années de naissance, numéros de don et de décès, années d'annulation. La section *Contrôle des données* signale les dossiers écartés.

## Fichiers de l'extension utilisés pour ce module

| Fichier | Rôle |
|---|---|
| `Civi/DonCorps/Contacts/Stats.php` | Extraction des données. `lignes()` sert à la page ; `Stats()` écrit `stats2.csv` dans ConfigAndLog |
| `Civi/DonCorps/Prevision/Modele.php` | Calcul : nettoyage, probabilités, test, projection, calendrier |
| `Civi/DonCorps/Prevision/Graphique.php` | Courbes en SVG |
| `CRM/DonCorps/Page/Prevision.php` et `templates/CRM/DonCorps/Page/Prevision.tpl` | Page de prévision |
| `settings/DonCorps.setting.php` | Paramètre `don_corps_centre_labo` |
| `xml/Menu/don_corps_prevision.xml` et `managed/Navigation_prevision.mgd.php` | Adresse de la page et entrée de menu |
