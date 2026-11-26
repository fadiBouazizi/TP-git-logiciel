# Rapport : Text-to-SQL sur Chinook (questions en français → requêtes SQL)

## 1. Objectif et architecture

Interroger la base Chinook (11 tables, SQLite) en français. Chaîne de traitement :

```
Question → generator.py (schéma + consignes + 3 exemples) → LLM (ollama, qwen2.5-coder:7b)
         → guard.py (nettoyage + SELECT uniquement) → executor.py (lecture seule, 10 s max)
         → erreur ? → message d'erreur renvoyé au LLM (2 corrections max) → résultat affiché (app.py)
```

La technique d'intelligence artificielle est un **modèle de langage** utilisé par *prompt engineering* : schéma extrait automatiquement et injecté dans le prompt, apprentissage *few-shot* (3 exemples, un par niveau de difficulté) et auto-correction à partir des erreurs SQLite.

## 2. Choix techniques

Voir le tableau « Technologies et justification » du README. Choix principaux : `sqlite3` pour une base en lecture seule sans installation ; `ollama` avec un modèle 7B spécialisé code (conseillé par le sujet, local et gratuit) ; `sqlparse` pour une vraie analyse syntaxique du garde SELECT ; `pandas` pour comparer les résultats ; `streamlit` pour une interface simple et moderne ; `matplotlib` pour les graphiques. Nous n'avons pas utilisé de framework web (Flask, React) car Streamlit suffit à afficher question, requête et tableau avec très peu de code.

**Évaluation.** On compare les *résultats* des deux requêtes (exactitude d'exécution), pas le texte SQL : alias, ordre des lignes et ordre des colonnes sont ignorés, les nombres sont arrondis à 2 décimales. Deux SQL différents donnant les mêmes données sont donc corrects. Nous interprétons « 2 essais au maximum » comme **2 corrections** après la première génération (3 tentatives au total).

## 3. Tests

`python tests.py` : 30 tests automatiques (sans Ollama) couvrant : base en lecture seule, schéma (11 tables, clés primaires/étrangères), 40 questions réparties 15/15/10 dont chaque requête de référence s'exécute et renvoie des lignes, refus de DELETE/DROP/UPDATE/INSERT/PRAGMA/requêtes multiples, comparaison de résultats, 3 exemples absents du jeu de test, boucle de correction (erreur renvoyée au modèle, maximum 2 corrections, rien d'exécuté si requête refusée), délai maximal. Un mode `--mock` simule un LLM pour tester le banc d'évaluation. L'interface a aussi été vérifiée avec le test headless de Streamlit.

## 4. Résultats (modèle `qwen2.5-coder:7b`, 40 questions)

| Configuration | Simple (15) | Jointure (15) | Agrégat (10) | Total (40) |
|---|---|---|---|---|
| Sans exemples | 14/15 (93 %) | 13/15 (87 %) | 7/10 (70 %) | 34/40 (85 %) |
| Sans exemples + correction | 14/15 (93 %) | 13/15 (87 %) | 7/10 (70 %) | 34/40 (85 %) |
| 3 exemples | 14/15 (93 %) | 13/15 (87 %) | 8/10 (80 %) | 35/40 (88 %) |
| 3 exemples + correction | 14/15 (93 %) | 13/15 (87 %) | 8/10 (80 %) | 35/40 (88 %) |

Graphique : `comparaison.png`. Détail de chaque échec : `rapport.md` (généré automatiquement) et `python show_failures.py`.
Une version précédente (dossier `v1`) donnait 31/40 sans exemples et 32/40 avec 3 exemples ; la version actuelle (`v2` = résultats à la racine) donne 34/40 et 35/40.
Avec 40 questions, un écart d'une ou deux questions n'est pas statistiquement significatif : l'effet des 3 exemples (+1) est une tendance, pas une preuve.

## 5. Analyse des erreurs

Échecs de la meilleure configuration (3 exemples + correction) : Q9, Q20, Q25, Q38, Q40. Sans exemples, s'ajoutent Q21 et Q35.

| Cause | Questions | Explication |
|---|---|---|
| **Confusion d'alias** (`T1`, `T2`, `T3`) | Q21, Q25, Q38, Q40 | Le modèle nomme les tables `T1/T2/T3` puis sélectionne la colonne de la mauvaise table : Q40 renvoie le nom de la *piste* au lieu du *genre*, Q38 le nom du *client* au lieu du *conseiller*, Q25 le nom de l'employé au lieu de son supérieur (auto-jointure), Q21 `T2.Name` alors que `PlaylistTrack` n'a pas de colonne `Name` (seule erreur SQL réelle). |
| **NULL contre chaîne vide** | Q9 | « Pas de société renseignée » : le modèle écrit `Company = ''` alors que la base contient des `NULL` (49 lignes contre 0). |
| **Question mal interprétée** | Q20, Q35 | Q20 : « le total de *chacune* des factures » → le modèle fait une somme unique au lieu de lister 7 lignes. Q35 : renvoie `GenreId` au lieu du nom du genre. |

Les agrégats (regroupements sur plusieurs tables) sont le niveau le plus difficile (70–80 %), les requêtes sur une seule table le plus facile (93 %).

## 6. Problèmes rencontrés

- **La boucle de correction n'a sauvé aucune question** (0 dans les 4 configurations). Seules deux requêtes ont produit une erreur SQL (Q21, Q38) et à chaque fois le modèle a renvoyé exactement la même requête après avoir reçu l'erreur (température 0, donc réponse déterministe). Les autres échecs sont des requêtes qui s'exécutent mais donnent un mauvais résultat : aucune erreur n'est signalée, la boucle ne se déclenche pas, comme le prévoit le sujet (correction « en cas d'erreur »). Pistes : température > 0 à la reprise, consigne « ne répète pas la même requête », message d'erreur plus court.
- **Réponses du LLM entourées de texte ou de balises** ```sql : traitées par `clean_sql` dans `guard.py`.
- **Valeurs en anglais dans la base, questions en français** (`'Brazil'`) : précisé dans le prompt système.
- **Requêtes trop lourdes** (produit cartésien) : délai maximal de 10 s dans `executor.py`.
- **Installation** : `requirements.txt` sans versions ; Streamlit trop ancien (< 1.50) plante sur `width="stretch"`. Versions désormais figées.
- **Limites** : une seule base, 40 questions, un seul modèle testé, résultats déterministes (température 0, graine fixe) mais dépendants de la version du modèle Ollama.
