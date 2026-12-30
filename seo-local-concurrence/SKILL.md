---
name: seo-local-concurrence
description: Audit SEO local face aux concurrents sur un mot-clé (ex. « installation vidéosurveillance la réunion »), mots-clés cherchés sur Google et absents du site, classement du site face à 5 concurrents, plan d'action, mise en ligne WordPress, fiche Google et note sévère.
---

# SEO local face à la concurrence

Méthode suivie pour sectem-pro.com sur « installation vidéosurveillance la réunion ». Elle s'applique à tout site d'entreprise locale et à tout mot-clé « métier + lieu ».

Toujours répondre en français. Être franc et sévère : pas d'encouragements, des faits mesurés.

## 0. Recherche de mots-clés (site au choix de l'utilisateur)

Objectif : savoir ce que les gens tapent vraiment sur Google, et quels mots-clés les concurrents travaillent alors que le site n'en parle pas.

1. **Inventaire du site** : lire le plan du site (wp-sitemap.xml ou sitemap.xml), puis pour chaque page (lue sans être connecté) relever titre, H1, H2 et les expressions de 2 à 4 mots les plus fréquentes. Résultat : la liste des sujets que le site couvre déjà.
2. **Mots-clés recherchés sur Google**, par ordre de fiabilité :
   - **Google Search Console** du site, si l'utilisateur y a accès : les requêtes réelles, avec impressions, clics et position. C'est la meilleure source.
   - **Planificateur de mots-clés Google Ads** dans Chrome (compte de l'utilisateur) : volumes mensuels et concurrence pour le lieu choisi (ex. La Réunion). Partir de 5 à 10 mots-clés « métier + lieu ».
   - **Suggestions de Google** dans Chrome : saisie semi-automatique, « Autres questions posées », « Recherches associées » en bas de page, pour chaque mot-clé principal.
   - Sans aucune de ces sources : le dire, et classer les mots-clés « probable / à vérifier » sans inventer de volume.
3. **Mots-clés des concurrents** : pour chaque concurrent, lire son plan du site et relever titres, H1, H2 et adresses de pages. En tirer les expressions « métier », « métier + ville », « problème client » (prix, autorisation, cyclone…).
4. **Écart** : un mot-clé est « absent » s'il n'apparaît dans aucun titre, H1 ou H2 du site, et « faible » s'il n'est que dans le texte. Ne jamais le compter présent sur la seule base du menu ou du pied de page.
5. **Livrable** : un tableau trié par priorité, une ligne par mot-clé :

| Mot-clé | Volume mensuel (source) | Concurrents qui le ciblent | Présence sur le site | Page à créer ou à modifier |
| --- | --- | --- | --- | --- |

   Priorité = volume élevé, intention d'achat (installation, prix, devis, installateur) et au moins 2 concurrents qui le ciblent. Regrouper les variantes proches sur une seule page plutôt qu'une page par variante.

## 1. Comparatif concurrents

1. Demander (ou reprendre) le mot-clé visé et la liste des concurrents. S'il n'y en a pas, en trouver 4 ou 5 par recherche web.
2. Pour chaque site, ouvrir la page d'accueil et la page la plus proche du mot-clé, et relever :
   - titre de la page, H1, adresse de la page ;
   - page dédiée au mot-clé (oui/non) et pages par ville ;
   - nombre de mots du contenu (sans menu ni pied de page) ;
   - adresse complète affichée, blog et rythme de publication ;
   - avis affichés, données structurées (LocalBusiness, Service, FAQPage), certifications citées.
3. Faire la même chose pour le site du client.
4. Le moteur de recherche disponible ne reproduit pas le classement Google : le dire clairement, ne jamais inventer une position.
5. Livrer un document (Claude Docs) : « En bref » avec les 5 actions prioritaires, tableau comparatif, ce que les concurrents font mieux, ce qu'il manque au site, plan d'action en cases à cocher, textes proposés (titre, H1, description), plan de la page dédiée, sources consultées avec la date.

## 1 bis. Classement face à 5 concurrents

Toujours classer le site analysé face à exactement 5 concurrents (ceux donnés par l'utilisateur, sinon les 5 premiers sites d'entreprises locales trouvés sur le mot-clé principal, hors annuaires et sites nationaux d'information).

1. **Position réelle sur Google** : dans Chrome, chercher le mot-clé principal sur google.com (et 2 ou 3 variantes, ex. « installateur … », « … + ville ») et relever, pour chacun des 6 sites, sa position dans les résultats classiques et sa présence dans la carte (pack local). Préciser que ce résultat dépend du lieu et du compte de la personne qui cherche. Si Google n'est pas accessible, le dire et ne jamais inventer une position.
2. **Note de chaque site** : appliquer aux 6 sites la même grille pondérée que la note d'évaluation (section 5), critère par critère, avec les mêmes règles de mesure. Un critère non mesurable pour un site est noté d'après ce qui est visible et signalé comme tel.
3. **Livrable** : un tableau de classement trié par note globale, le site analysé mis en évidence :

| Rang | Site | Note globale /10 | Position Google (mot-clé principal) | Carte Google | Point fort | Point faible |
| --- | --- | --- | --- | --- | --- | --- |

   Puis un graphique : une barre par site (note globale), le site analysé en bleu, les autres en gris. Sous le graphique, une phrase : à quel rang est le site, combien de points le séparent du premier, et sur quels critères se fait l'écart.
4. Si la note globale et la position Google ne vont pas dans le même sens (un site mal noté mais bien placé), le dire : cela signale généralement l'ancienneté, les liens ou les avis Google, que la grille mesure mal.

## 2. Mise en ligne (WordPress)

Avant de modifier un site en production, vérifier que l'utilisateur a demandé l'exécution (« lance le plan », « vas-y »).

1. **Page dédiée** : adresse /<metier>-<lieu>/, 850 à 1 000 mots, mot-clé dans le titre, le H1 et l'adresse ; sections particuliers, professionnels, méthode, matériel, communes desservies, FAQ, bouton devis. Liens vers elle depuis l'accueil et le blog.
2. **Accueil** : H1 et titre avec métier + lieu (+ code département, ex. 974).
3. **Titres et descriptions** : petite extension maison (filtre pre_get_document_title, priorité haute) si le thème ou une extension SEO ne le permet pas.
4. **Données structurées** : vérifier d'abord ce qui existe (ne pas créer de doublon LocalBusiness). Ajouter Service, BreadcrumbList, FAQPage sur la page dédiée ; compléter le LocalBusiness avec le même @id.
5. Après chaque modification : recharger la page, vérifier l'absence d'erreur fatale et la validité du JSON-LD.

Outils : éditeur de thème et d'extensions de WordPress (via Chrome), ou API REST avec le nonce de l'admin. Ne jamais saisir de mot de passe : demander à l'utilisateur de se connecter.

## 3. Fiche Google Business Profile

- Compléter : site web, réseaux sociaux, catégorie principale précise + 2 secondaires, description de 750 caractères max avec métier + lieu, date de création, horaires.
- **Adresse** : demander si les clients peuvent venir sur place. Si c'est un dépôt ou un domicile, garder la fiche en « zone desservie » (adresse masquée) et ne pas afficher la rue sur le site non plus : le site doit dire la même chose que Google.
- Toute modification passe en examen chez Google : le signaler.

## 4. Avis

- Lire les avis disponibles (Facebook, Google). Si des avis paraissent suspects (même jour, profils étrangers, textes identiques), le dire franchement : les faux avis sont sanctionnés (DGCCRF). Laisser la décision à l'utilisateur, qui connaît ses clients.
- Afficher sur le site seulement les avis confirmés, avec nom, source et date, sans statistique gonflée et sans données structurées AggregateRating sur ses propres avis.
- Proposer d'envoyer le lien d'avis Google après chaque chantier (WhatsApp ou e-mail).

## 5. Note d'évaluation sévère

Ajouter un onglet « Note d'évaluation » au document. Note sur 10 par critère, pondérée :

| Critère | Poids |
| --- | --- |
| Ciblage du mot-clé (titre, H1, adresse) | 15 % |
| Contenu de la page ciblée | 15 % |
| Couverture locale (pages par ville) | 15 % |
| Liens venant d'autres sites | 15 % |
| Preuves de travail réel (chantiers, photos, chiffres) | 10 % |
| Fiche Google Business Profile | 10 % |
| Avis clients | 5 % |
| Technique (HTTPS, plan du site, canonique, alt, données structurées, H1 des pages) | 10 % |
| Blog | 5 % |

- Mesurer avant de noter : pages lues sans être connecté (sinon la barre d'admin fausse le nombre de mots), plan du site (pages mortes ou de commande à retirer), H1 de chaque page principale.
- Ce qui n'est pas mesurable ici (liens entrants, nombre d'avis Google) : le dire et noter d'après ce qui est visible.
- Contenu de l'onglet : note globale et verdict en tête (peut-il entrer dans le top 3 ?), graphique en barres des notes (notes de 3 ou moins en bleu, ligne de la note globale), tableau constat / meilleur concurrent, actions classées par effet en cases à cocher, délai réaliste (3 à 6 mois) et suivi par Google Search Console.

## Pièges connus

- Pages par ville copiées en changeant seulement le nom : pénalisées. Chaque page doit avoir des chantiers réels de la commune.
- Ce qui fait vraiment monter (chantiers réels, avis Google, liens) dépend de l'utilisateur : demander photos et infos de chantiers plutôt que d'inventer.

successfully downloaded text file (SHA: e12916984f70130706e1217946ec99216f244bca)