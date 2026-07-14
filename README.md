[Lacentrale Scraper](https://apify.com/consummate_joy/lacentrale-scraper?fpr=data)

Transformez une simple recherche La Centrale en données prêtes à exploiter.

Cet Actor permet de récupérer rapidement les annonces automobiles correspondant à vos critères, avec un niveau de détail idéal pour la prospection, la veille marché, l'analyse de prix et la centralisation de leads.

## Pourquoi choisir cet Actor

- Gagnez un temps considérable sur la collecte d'annonces
- Centralisez automatiquement les données utiles dans un dataset propre
- Surveillez les nouvelles opportunités dès leur mise en ligne
- Récupérez des informations directement exploitables pour vos outils internes
- Exportez facilement les résultats en JSON, CSV ou Excel

## Ce que vous obtenez

Pour chaque annonce, l'Actor peut fournir :

- lien de l'annonce
- identifiants de référence
- titre et informations véhicule
- prix
- données de kilométrage et d'année
- informations vendeur
- téléphone
- localisation
- image principale
- galerie d'images
- date de publication
- horodatage de collecte

## Cas d'usage

- Veille concurrentielle automobile
- Détection de nouvelles annonces dans une zone précise
- Constitution d'une base de leads vendeurs
- Analyse de prix par modèle, marque ou région
- Alimentation d'un CRM ou d'un outil métier
- Enrichissement de tableaux de bord et pipelines data

## Input

L'Actor est simple à lancer.

| Champ | Type | Requis | Description |
| --- | --- | --- | --- |
| `searchUrl` | string | ✅ | URL de recherche La Centrale |
| `maxAnnonces` | integer | ❌ | Nombre maximum d'annonces à traiter. Défaut : `50` |
| `detailConcurrency` | integer | ❌ | Concurrence sur les pages détail. Défaut : `2` |
| `capsolverApiKey` | string | ❌ | Clé API CapSolver utilisée si un challenge DataDome est détecté |

### Exemple d'input

```
{
    "detailConcurrency": 10,
    "maxAnnonces": 50,
    "searchUrl": "https://www.lacentrale.fr/listing?customerFamilyCodes=PART&distance=1&dptCp=59300&mileageMax=160000&sortBy=firstOnlineDateDesc",
    "useResidentialProxy": true
}
```

## Output

Les résultats sont enregistrés dans le dataset Apify par défaut.

### Exemple de sortie

```
{
  "url": "https://www.lacentrale.fr/auto-occasion-annonce-66103958522.html",
  "id": "66103958522",
  "reference": "B103958522",
  "titre": "RENAULT CLIO III phase 2",
  "marque": "RENAULT",
  "modele": "CLIO",
  "version": "RENAULT CLIO III (2) 1.5 DCI 75 TOMTOM LIVE 5P ECO2",
  "prix": 4500,
  "kilometrage": 155000,
  "annee": 2011,
  "energie": "DIESEL",
  "boite": "MECANIQUE",
  "type_vendeur": "particulier",
  "nom_vendeur": "M ou Mme J.",
  "telephone": "0744161978",
  "image_url": "https://image-annonce.lacentrale.fr/1096x829/B103958522_STANDARD_0.jpg",
  "images": [
    "https://image-annonce.lacentrale.fr/1096x829/B103958522_STANDARD_0.jpg"
  ],
  "date_publication": "Publiee aujourd'hui",
  "scrapedAt": "2026-04-15T12:14:48.041Z"
}
```

## Bénéfices métier

- Accélérez votre sourcing automobile
- Réduisez le temps passé à copier-coller les annonces
- Structurez vos recherches en données actionnables
- Passez plus vite de l'identification à la prise de contact
- Donnez à vos équipes une base exploitable immédiatement

## Pour qui

Cet Actor est particulièrement pertinent pour :

- marchands automobiles
- négociants
- équipes commerciales
- analystes marché
- experts pricing
- agences data
- spécialistes automatisation

## Export et intégration

Une fois le run terminé, vous pouvez :

- exporter les résultats en JSON
- exporter en CSV
- exporter en Excel
- consommer les données via API
- brancher l'Actor dans vos workflows et outils internes

## Utilisation responsable

Respectez les CGU de La Centrale, le RGPD et les règles applicables à votre usage des données collectées.