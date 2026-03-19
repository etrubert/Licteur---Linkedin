# Licteur - LinkedIn #Decathlon Scraper

Script Python qui recherche et collecte les posts LinkedIn publics mentionnant **#Decathlon**, postés par des personnes **externes** à l'entreprise Decathlon.

## Ce que fait le script

1. Recherche des posts via DuckDuckGo (pas besoin de compte LinkedIn) — 33 requêtes au total
2. Scrape le contenu public de chaque post trouvé (meta tags, JSON-LD, HTML)
3. Filtre automatiquement les posts de Decathlon et de ses employés
4. Ne garde que les posts des **21 derniers jours**
5. Télécharge les images dans un dossier `images/`
6. Génère un résumé de chaque post via **Claude Haiku** (AI)
7. Exporte tout dans `resultats_decathlon.json`

> Les URLs bloquées par LinkedIn (code 999) sont quand même conservées dans le JSON avec le statut `non_scraped_linkedin_bloque`.

## Installation

```bash
# 1. Installer les dépendances
pip install -r requirements.txt

# 2. Configurer la clé API Claude (pour les résumés)
cp .env.example .env
# Puis édite .env et mets ta clé ANTHROPIC_API_KEY
```

### Obtenir une clé API Anthropic

1. Va sur https://console.anthropic.com/
2. Crée un compte (gratuit)
3. Va dans **API Keys > Create Key**
4. Copie la clé dans ton fichier `.env`

> Sans clé API, le script fonctionne quand même mais les résumés seront juste le texte tronqué (200 caractères).

## Utilisation

```bash
python scraper.py
```

Le script va :
- Chercher sur tous les hashtags Decathlon (France, UK, India, etc.)
- Afficher sa progression en temps réel (5 étapes numérotées)
- Créer `resultats_decathlon.json` et le dossier `images/`

## Structure du JSON de sortie

```json
{
  "metadata": {
    "date_extraction": "2026-03-18T10:00:00",
    "periode": "derniers 21 jours",
    "hashtags_recherches": ["#decathlon", "#DecathlonFrance", "..."],
    "nombre_recherches": 33,
    "nombre_urls_trouvees": 120,
    "nombre_posts_scrapes": 75,
    "nombre_posts_non_scrapes": 45,
    "nombre_posts_total": 120
  },
  "posts": [
    {
      "url": "https://linkedin.com/posts/...",
      "auteur": "Jean Dupont",
      "titre_auteur": "Coach sportif indépendant",
      "date": "2026-03-15",
      "texte": "Contenu complet du post...",
      "resume": "Résumé généré par Claude AI...",
      "statut": "scraped",
      "mentions": ["@Nike", "@Adidas"],
      "images": ["https://...original_url"],
      "images_locales": ["images/jean-dupont_a1b2c3.jpg"],
      "nb_likes": 150,
      "nb_commentaires": 12,
      "commentaires": []
    }
  ]
}
```

**Valeurs possibles pour `statut`** :
- `scraped` — post récupéré avec succès
- `non_scraped_linkedin_bloque` — URL trouvée mais LinkedIn a bloqué le scraping

## Limitations

- **Posts publics uniquement** : seuls les posts visibles sans connexion LinkedIn sont accessibles
- **Couverture partielle** : dépend de ce que DuckDuckGo a indexé
- **Pas de commentaires** : LinkedIn ne rend pas les commentaires accessibles sans authentification
- **Rate limiting** : des délais aléatoires (2-5 s) sont ajoutés entre les requêtes
- **LinkedIn peut bloquer** : si trop de requêtes, LinkedIn renvoie un code 999 — les URLs sont quand même conservées

## Hashtags recherchés

Le script cherche automatiquement ces variantes :
- `#decathlon`, `#DecathlonFrance`, `#DecathlonSport`
- `#DecathlonIndia`, `#DecathlonItalia`, `#DecathlonBelgium`
- `#DecathlonPolska`, `#DecathlonDeutschland`
- `#DecathlonUK`, `#DecathlonBrasil`, `#DecathlonCanada`

Plus des recherches thématiques : avis client, partenariat, innovation, marques propres (Quechua, Kipsta, Domyos, B'Twin, Forclaz, Kalenji, Tribord, Nabaiji, Rockrider…).

Tu peux modifier la liste `HASHTAGS` et `SEARCH_QUERIES` dans `scraper.py` pour ajouter d'autres variantes.

## Dépendances

| Package | Rôle |
|---|---|
| `requests` | Requêtes HTTP |
| `beautifulsoup4` | Parsing HTML |
| `ddgs` | Recherche DuckDuckGo |
| `anthropic` | Résumés via Claude Haiku |
| `python-dotenv` | Chargement du `.env` |
