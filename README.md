# Boardgame Analytics — V1 (phase “stats-only”)

**But** : explorer l’espace des jeux de société (BoardGameGeek) sous l’angle **durée ↔ complexité ↔ popularité ↔ notes**, sans utiliser encore les catégories/mécaniques.  
On veut : des cartes lisibles, des tendances, des niches, une détection **sous/sur-cotés**, et une **reco par similarité** basique mais solide.

> V1 = **stats-only** (pas de labels de catégories/mécaniques).  
> V2 (à venir) = intégration des **genres/mécaniques** + outils **interactifs**.

---

## Données & périmètre

- Source : Kaggle — *Board Games Database from BoardGameGeek* (threnjen).  
- Table de base : `GAMES` (variables principales : `Name`, `YearPublished`, `AvgRating`, `BayesAvgRating`, `GameWeight`, `MinPlayers`, `MaxPlayers`, `MfgPlayTime`, `NumUserRatings`, etc.).
- **Filtrage V1** (cohérence & robustesse) :
  - fenêtres raisonnables d’**année** (jusqu’à 2021) et de **durée**,
  - cohérence de la **plage joueurs** (`min ≤ max`),
  - exclusion des **weight = 0** (non informatifs),
  - seuils sur le nombre de **votes** pour éviter le bruit (version “soft” et “strict”).
- Sortie : `data/processed/bgg_games_v2_soft.csv` (jeu principal utilisé en V1).

---

## Features (simples & dérivées)

**Simples**  
- `playing_time` (minutes) — durée “typique”  
- `weight` — complexité (1 = très simple, 5 = expert)  
- `avg_rating`, `bayes_rating` — notes utilisateur  
- `num_ratings` — popularité (brute)  
- `year` — année de sortie  
- `min_players`, `max_players`

**Dérivées**  
- `players_avg = (min_players + max_players)/2` — format moyen  
- `time_per_player = playing_time / players_avg` — **rythme** ressenti à la table  
- `pop_score = rank_pct(num_ratings)` — popularité **relative** (robuste aux ordres de grandeur)  
- `weight_per_hour = weight / (playing_time/60)` — **densité** de complexité  
- **Intensité** (étiquette V1 sans labels externes) :  
  `intensity_score = 0.6·z(weight) + 0.4·z(playing_time)`  
  → terciles : **famille / medium / expert**

> **Pourquoi ces features ?**  
> - Elles couvrent tes axes “**simplicité ↔ expert**” et “**court ↔ long**” avec des métriques interprétables.  
> - `time_per_player` & `weight_per_hour` capturent des **sensations de table** (rythme/densité).  
> - `pop_score` évite de comparer naïvement des volumes de votes très inégaux.

---

## Méthodo (V1)

1. **Préparation** : cleaning soft/strict, construction des features ci-dessus.  
2. **Clustering (optionnel)** : KMeans (*k=12*) sur features standardisées.  
3. **UMAP (2D)** : visualisation de la similarité (cartographier les jeux).  
4. **Tendances** : médianes annuelles lissées (rolling 3), + version **moderne (≥1990)**.  
5. **Cartes & heatmaps** : poids × durée, format joueurs × intensité, etc.  
6. **Sous/sur-cotés** : modèle Ridge (features = `weight`, `playing_time`, `year`, `log(num_ratings)`) → résidu `observé − prédit`.  
7. **Reco “contenu”** : similarité cosinus sur features standardisées, avec filtres (`players`, `max_time`, `intensity`).

> **Similarité cosinus** : insensible à la **norme** (l’échelle absolue).  
> On compare la **direction** (le **profil**) des features, donc deux jeux qui “se ressemblent” par leur structure (durée/poids/pop) seront proches, même si leurs valeurs sont à des échelles différentes.

---

## Quelques résultats (V1)

### Carte UMAP (couleur = cluster)
<p align="center">
  <img src="reports/figures/umap_clusters.png" width="72%"/>
</p>

- L’espace forme **plusieurs “continents”** : familles naturelles par combinaisons **poids/durée/popularité**.  
- Utile pour “montrer” la reco : proximité 2D ≈ similarité de profil.

---

### Formats joueurs × intensité (médiane Bayes)
<p align="center">
  <img src="reports/figures/players_format_by_intensity.png" width="72%"/>
</p>

- **Experts 3–4 joueurs** performent légèrement mieux (≈ **5.63–5.67**).  
- **Famille** : médianes **très homogènes** (~5.52) quel que soit le format 2–6 joueurs.  
- **Solo medium/expert** ne sont pas boudés (~5.60–5.61).

**Fun fact** : Le **3 joueurs expert** ressort souvent comme “sweet spot” median — ni trop long, ni trop léger.

---

### Poids × durée (MAP des médianes Bayes)
<p align="center">
  <img src="reports/figures/map_weight_time_rating.png" width="72%"/>
</p>

- Le coin **moyen+ / lourd** × **60–90 min** est le plus favorable en médiane.  
- Les extrêmes **très légers** (ultra-court/ultra-long) sous-performent légèrement.

---

### Popularité ↔ qualité
<p align="center">
  <img src="reports/figures/popularity_vs_rating_kde.png" width="72%"/>
</p>

- Relation **marquée** : plus il y a de votes (log), plus la note tend à monter.  
- Mais on observe des **perles peu votées** et des **blockbusters moyens** (voir les quadrants dans le notebook).

---

### Sous-cotés / Sur-cotés (modèle simple)
<p align="center">
  <img src="reports/figures/underrated_top20.png" width="48%"/> 
  <img src="reports/figures/overrated_top20.png" width="48%"/>
</p>

- On ajuste un modèle **Ridge** avec `weight`, `playing_time`, `year`, `log(num_ratings)`.  
- **Résidu = observé − prédit** :  
  - **positif** → **sous-coté** (meilleur que prévu),  
  - **négatif** → **sur-coté** (moins bon que prévu).
- Exemples **sous-cotés** (résidu +) : *Pandemic Legacy S1, Brass: Birmingham, Gloomhaven…*  
- Exemples **sur-cotés** (résidu −) : “classiques” grand public (ex. *Candy Land, Monopoly, UNO…*) une fois qu’on contrôle le poids/durée/année/popularité.

**Fun fact** : le nuage **Prédit vs Observé** est bien centré sur la diagonale → un simple modèle linéaire capte déjà une grosse part de la variance.

---

### Rythme & densité (ressenti à la table)
<p align="center">
  <img src="reports/figures/time_per_player_vs_rating.png" width="48%"/>
  <img src="reports/figures/weight_per_hour_vs_rating.png" width="48%"/>
</p>

- `time_per_player` (min/joueur) a une **pente positive légère** : laisser plus d’espace **n’est pas pénalisant**, voire **légèrement valorisé**.  
- `weight_per_hour` (densité) corrèle **faiblement négatif** avec la note : compresser beaucoup de complexité par heure ne garantit pas de meilleures notes.

---

### Évolution des intensités (≥1990, lissage 3 ans)
<p align="center">
  <img src="reports/figures/intensity_share_over_time.png" width="72%"/>
</p>

- Part **famille** en hausse jusqu’au milieu des années 2010,  
- **expert** en baisse puis plateau,  
- **medium** reste le socle majoritaire.

---

## Recommandation (V1)

- **Moteur “contenu”** : similarité **cosinus** sur features standardisées (`weight`, `playing_time`, `year`, `log(num_ratings)`, `players_avg`, `time_per_player`, `weight_per_hour`, `pop_score`).  
- **Filtres** : `max_time`, `players`, `intensity`.  
- **Baseline simple** : plus proches voisins en (`weight`, `playing_time`) uniquement (“double_jeu”) pour comparer.

> Pourquoi la cosinus ?  
> - **Insensible à la norme** : on compare la **direction** (le **profil**) plus que l’échelle brute.  
> - Idéale pour dire “ce jeu ressemble à…” avec des unités hétérogènes.

---

## Reproduire

1) Crée l’environnement (`environment.yml`) puis active-le.  
2) Télécharge les données Kaggle dans `data/raw/`.  
3) Ouvre les notebooks dans l’ordre **01 → 02 → 03 → 04**.  
4) Toutes les figures (PNG) vont dans `reports/figures/`, et quelques tableaux agrégés (CSV) dans `data/processed/`.

> Conseillé : `nbstripout --install` pour garder des notebooks sans outputs dans Git.

---

## Limites & pistes (V2)

### Ce que couvre V1
- Vue **globale** et **interprétable** : durée, complexité, popularité, notes.  
- Cartes & heatmaps (poids×durée, format×intensité), tendances modernes.  
- Détection **sous/sur-cotés** (Ridge simple).  
- Reco **contenu** robuste, sans labels externes.

### V2 — avec labels (MECHANICS/THEMES/SUBCATEGORIES)
- **Évolutions des genres** dans le temps (timelines).  
- **“Quel genre marche le mieux ?”** — par note/popularité, sous/sur-cotage **par genre**.  
- **Niches** : combinaisons **genre × intensité × format** sous-adressées mais appréciées.  
- **Outils interactifs** (repo dédié) :
  - “**sous/sur-cotés**” filtrables (année/genre/format),  
  - **reco** : “tu entres un jeu → j’explique 10 proches et **pourquoi**”,  
  - “**mon thème préféré**” : mini-dashboard (évolution, best-sellers, plus complexes/courts/longs, sous-cotés, mieux notés).

---

## Licence & données

- Code : MIT (ou à préciser).  
- Données : https://www.kaggle.com/datasets/threnjen/board-games-database-from-boardgamegeek
pas de redistribution brute dans ce repo.

---

> Projet développé par tsauffisseau - Théophile Sauffisseau<br>

> *(Machine Learning Engineer Student, 2025)*


"# boardgame_analysis" 
