# Netflix Catalog Analysis

**Data Cleaning · Data Modeling · Exploratory Data Analysis (EDA)**

Projet académique réalisé dans le cadre d'un atelier de préparation et d'analyse de données. À partir d'un instantané du catalogue Netflix, l'objectif est de transformer un fichier CSV brut en données structurées, fiables et faciles à explorer avec Python et Pandas.

## Objectifs

- Diagnostiquer les problèmes d'encodage, de valeurs manquantes et de types de données.
- Vérifier l'unicité de l'identifiant de chaque titre (`show_id`).
- Séparer les durées des films (minutes) et des séries (saisons).
- Structurer les champs multivalués dans des tables annexes.
- Analyser les tendances et la composition du catalogue.

## Méthodologie

| Étape | Traitement |
| --- | --- |
| Importation | Lecture du CSV en Latin-1 et conservation d'une copie brute |
| Data Cleaning | Suppression des colonnes vides, validation des identifiants, conversion des dates |
| Data Transformation | Harmonisation des durées, création des variables temporelles |
| Data Modeling | Extraction des pays, genres et acteurs via `str.split()` et `explode()` |
| EDA | Agrégations, fréquences, jointures et statistiques descriptives |
| Export | Tables CSV encodées en UTF-8, reliables par `show_id` |

## Résultats clés

Valeurs observées dans les sorties du notebook initial, pour la version du dataset utilisée pendant l'atelier.

| Indicateur | Résultat |
| --- | ---: |
| Titres dans le catalogue | 8 809 |
| Films | 6 132 (69,6 %) |
| Séries | 2 677 (30,4 %) |
| Année avec le plus d'ajouts | 2019 (2 016) |
| Jour avec le plus d'ajouts | Vendredi (2 500) |
| Durée moyenne des films | 99,6 min |
| Durée médiane des films | 98 min |
| Nombre moyen de saisons par série | 1,76 |

Les 50 % centraux des durées de films se situent entre 87 et 114 minutes (premier et troisième quartiles). Parmi les catégories les plus représentées figurent International Movies, Dramas et Comedies.

## Modèle de données

```mermaid
erDiagram
    NETFLIX_CLEANED ||--o{ COUNTRIES_EXPLODED : show_id
    NETFLIX_CLEANED ||--o{ CATEGORIES_EXPLODED : show_id
    NETFLIX_CLEANED ||--o{ CAST_LIST : show_id
    NETFLIX_CLEANED {
        string show_id PK
        string type
        string title
        datetime date_added
    }
    COUNTRIES_EXPLODED {
        string show_id FK
        string countries
    }
    CATEGORIES_EXPLODED {
        string show_id FK
        string categories
    }
    CAST_LIST {
        string show_id FK
        string cast_list
    }
```

Les tables annexes contiennent une ligne par association titre-pays, titre-catégorie ou titre-acteur. Le même identifiant peut donc y apparaître plusieurs fois.

## Technologies et compétences

- Python, Pandas, Jupyter Notebook
- Data quality, gestion des valeurs manquantes, manipulation des dates
- Data modeling, transformation de données et jointures
- Analyse exploratoire et statistiques descriptives

## Exécution

1. Cloner le dépôt ou télécharger ses fichiers.
2. Placer le fichier `netflix_titles.csv` fourni pour l'atelier à la racine du dossier.
3. Installer les dépendances :
   ```bash
   python -m pip install -r requirements.txt
   ```
4. Lancer Jupyter :
   ```bash
   jupyter notebook netflix_analysis.ipynb
   ```
5. Exécuter les cellules dans l'ordre depuis un kernel redémarré.

Les quatre exports CSV sont générés à la fin du notebook.

## Structure du dépôt

```text
netflix-catalog-analysis/
├── README.md
├── netflix_analysis.ipynb
├── requirements.txt
└── .gitignore
```

## Source et limites

Le CSV provient du matériel fourni pour un atelier académique. Sa provenance exacte et ses conditions de redistribution restent à confirmer ; le fichier source et les exports ne sont pas inclus. Les résultats décrivent un instantané du catalogue, et non le catalogue actuel, les audiences ou la popularité auprès des abonnés. Une recherche de mot-clé dans les descriptions n'établit pas à elle seule une thématique. La version réorganisée du notebook doit être réexécutée sur le CSV d'origine pour confirmer les résultats.

## Auteur

**Youan KADJA** — Élève ingénieur en Data Science, IMT Atlantique.
