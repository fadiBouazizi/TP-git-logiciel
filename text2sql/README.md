# Text-to-SQL : interroger la base Chinook en français

> Sujet 8 : *Questions en français vers requêtes SQL (Text-to-SQL)*.

**Réalisé par :** Bouazizi Fadi, Gharsa Salim, Mansour Walid

Pose une question en français (« Quels sont les 5 clients qui ont le plus dépensé ? ») : un modèle de langage
génère la requête SQL, elle est vérifiée (**SELECT uniquement**), exécutée sur la base Chinook (SQLite, **lecture seule**),
puis affichée avec son résultat. Le projet contient aussi un banc d'évaluation de 40 questions qui mesure objectivement
la qualité des requêtes générées.

Rapport détaillé : **[rapport_final.md](rapport_final.md)**.

## Sommaire

1. [Comment ça marche](#comment-ça-marche)
2. [Algorithme et modèle utilisé](#algorithme-et-modèle-utilisé)
3. [Bibliothèques](#bibliothèques)
4. [Dataset et source](#dataset-et-source)
5. [Taille et répartition des données](#taille-et-répartition-des-données)
6. [Prétraitement](#prétraitement)
7. [Méthode d'entraînement](#méthode-dentraînement)
8. [Protocole de test](#protocole-de-test)
9. [Métriques d'évaluation](#métriques-dévaluation)
10. [Résultats obtenus](#résultats-obtenus)
11. [Limites](#limites)
12. [Structure du projet](#structure-du-projet)
13. [Installation](#installation)
14. [Utilisation](#utilisation)
15. [Correspondance avec le sujet](#correspondance-avec-le-sujet)
16. [Tests](#tests)
17. [Sécurité](#sécurité)
18. [Mise en ligne (facultatif)](#mise-en-ligne-facultatif)
19. [Licence et crédits](#licence-et-crédits)

## Comment ça marche

```
Question (français)
      │
      ▼
generator.py ── schéma (db.py) + consignes + 3 exemples ──► LLM (ollama : qwen2.5-coder:7b)
      │
      ▼
guard.py ── nettoyage (balises ```sql) + refus de tout ce qui n'est pas un SELECT
      │
      ▼
executor.py ── exécution en lecture seule (10 s maximum)
      │
      ├── erreur ──► message d'erreur renvoyé au modèle ──► nouvelle tentative (2 corrections max)
      ▼
Résultat (tableau, requête SQL, graphique) dans l'interface Streamlit (app.py)
```

**Comment on juge une requête correcte :** on exécute la requête générée et la requête de référence, puis on compare les
**résultats** (exactitude d'exécution), pas le texte SQL. Alias, ordre des lignes et ordre des colonnes sont ignorés ;
les nombres sont arrondis à 2 décimales (`executor.same_result`).

## Algorithme et modèle utilisé

- **Modèle** : `qwen2.5-coder:7b` (Qwen2.5-Coder, Alibaba Cloud), 7 milliards de paramètres, modèle de langage spécialisé dans le code, exécuté localement via **Ollama**. Variante en ligne facultative : `llama-3.3-70b-versatile` (Meta) via l'API Groq.
- **Technique** : *prompt engineering*, sans entraînement du modèle. Le prompt système contient :
  1. le **schéma complet** de la base (tables, colonnes, clés primaires et étrangères), extrait automatiquement ;
  2. des **consignes** (générer une seule requête SQLite, de type SELECT) ;
  3. **3 exemples *few-shot*** (un par niveau de difficulté : simple, jointure, agrégat).
- **Algorithme de génération** (`pipeline.py`) :
  1. le modèle génère une requête à partir de la question ;
  2. `guard.py` nettoie la sortie et refuse tout ce qui n'est pas un SELECT unique ;
  3. `executor.py` exécute la requête en lecture seule (10 s maximum) ;
  4. en cas d'erreur SQLite, le message d'erreur est renvoyé au modèle pour **auto-correction**, jusqu'à **2 corrections** (3 tentatives au plus).

## Bibliothèques

| Bibliothèque | Rôle dans le projet |
|---|---|
| `sqlite3` (standard Python) | ouvrir Chinook en lecture seule (`mode=ro`), lire le schéma, exécuter les requêtes |
| `ollama` + `qwen2.5-coder:7b` | génère le SQL depuis le schéma et la question (local, gratuit, aucune donnée envoyée) |
| `sqlparse` | nettoie la sortie du LLM, vérifie « une seule instruction SELECT » (vraie analyse syntaxique, plus fiable qu'une regex) |
| `pandas` | tableaux de résultats, comparaison généré / référence |
| `streamlit` | interface web : question, SQL généré, tableau, graphique |
| `matplotlib` | graphique automatique du résultat et graphique du rapport (`comparaison.png`) |
| `urllib` + Groq (optionnel) | variante en ligne si `GROQ_API_KEY` est définie, sans dépendance supplémentaire |

Les versions exactes sont figées (`==`) dans `requirements.txt`.

## Dataset et source

- **Base utilisée** : **Chinook**, base d'exemple représentant une boutique de musique en ligne (artistes, albums, morceaux, clients, factures, employés).
- **Source** : dépôt officiel <https://github.com/lerocha/chinook-database> (licence libre). Nous utilisons la version SQLite : `data/chinook.sqlite`.
- **Contenu** : 11 tables reliées par des clés étrangères : `Artist`, `Album`, `Track`, `Genre`, `MediaType`, `Playlist`, `PlaylistTrack`, `Customer`, `Employee`, `Invoice`, `InvoiceLine`.
- **Jeu de test** : les 40 questions en français et leurs requêtes SQL de référence ont été écrites par nous (`build_questions.py` → `questions.json`). Chaque requête de référence est exécutée et vérifiée (résultat non vide).

## Taille et répartition des données

**Base Chinook** (ordres de grandeur) : 11 tables ; environ 3 500 morceaux, 350 albums, 275 artistes, 59 clients, 412 factures et 2 240 lignes de facture.

**Jeu de test : 40 questions**

| Niveau | Nombre | Contenu |
|---|---|---|
| `simple` | 15 | une seule table |
| `jointure` | 15 | jointures entre plusieurs tables |
| `agrégat` | 10 | regroupements et agrégats (`GROUP BY`, `COUNT`, `SUM`, `AVG`…) |

**Exemples *few-shot*** : 3 exemples (un par niveau), **volontairement hors du jeu de test** (vérifié par un test automatique) pour éviter toute fuite de données.

**Répartition entraînement / validation / test** : comme le modèle **n'est pas entraîné** (voir ci-dessous), il n'y a pas de jeu d'entraînement ni de validation. Les 40 questions servent uniquement de **jeu de test**, et les 3 exemples du prompt sont séparés de celui-ci.

## Prétraitement

- **Schéma** : extraction automatique depuis SQLite (tables, colonnes, types, clés primaires et étrangères) par `db.py`, puis injection dans le prompt.
- **Sortie du modèle** : suppression des balises Markdown (```` ```sql ````) et du texte parasite, découpage avec `sqlparse` (`guard.py`).
- **Validation** : une seule instruction, de type SELECT (les CTE `WITH … SELECT` sont acceptés) ; mots-clés d'écriture refusés, même dans une sous-requête.
- **Comparaison des résultats** (`executor.same_result`) : alias de colonnes, ordre des lignes et ordre des colonnes ignorés ; nombres arrondis à 2 décimales.

## Méthode d'entraînement

**Aucun entraînement ni fine-tuning n'a été réalisé.** Le modèle `qwen2.5-coder:7b` est utilisé tel quel, sans modification de ses poids. L'adaptation à la tâche se fait uniquement par :

1. le **schéma** de la base placé dans le prompt ;
2. les **3 exemples *few-shot*** ;
3. l'**auto-correction** à partir des messages d'erreur SQLite (2 corrections maximum).

Le fine-tuning (LoRA / QLoRA sur des centaines de paires question/SQL vérifiées, avec jeux d'entraînement, validation et test séparés) est une piste d'amélioration décrite dans [Limites](#limites).

## Protocole de test

1. Pour chacune des **40 questions**, le pipeline génère une requête avec le modèle `qwen2.5-coder:7b`.
2. La requête générée et la **requête de référence** sont exécutées sur Chinook (lecture seule).
3. Les deux **résultats** sont comparés (et non le texte SQL) avec `executor.same_result`.
4. **Quatre configurations** sont évaluées sur les mêmes 40 questions et le même modèle :
   - sans exemples ;
   - sans exemples + correction (2 corrections max) ;
   - 3 exemples ;
   - 3 exemples + correction.
5. Les résultats bruts sont enregistrés dans `results_*.json` ; `report.py` produit `rapport.md` et `comparaison.png` ; `show_failures.py` détaille les questions ratées.
6. En complément, **30 tests automatiques** (`tests.py`, sans ollama, avec de faux modèles) vérifient la base, le garde SELECT, l'exécution, les questions, le prompt, le pipeline et le banc d'évaluation.

Commande : `python evaluate.py --config all` (nécessite ollama).

## Métriques d'évaluation

- **Exactitude d'exécution** (*execution accuracy*) : proportion de questions pour lesquelles le résultat de la requête générée est identique à celui de la requête de référence. C'est la métrique principale.
- Elle est calculée **globalement** (sur 40) et **par niveau de difficulté** (simple, jointure, agrégat).
- **Gain de la boucle de correction** : nombre de questions sauvées grâce aux corrections.
- **Gain des exemples *few-shot*** : différence entre les configurations avec et sans exemples.
- **Robustesse du système** : 30 tests automatiques, dont le refus de toute requête non-SELECT.

## Résultats obtenus

Résultats du modèle local `qwen2.5-coder:7b` :

| Configuration | Simple (15) | Jointure (15) | Agrégat (10) | Total (40) |
|---|---|---|---|---|
| Sans exemples | 14/15 (93 %) | 13/15 (87 %) | 7/10 (70 %) | **34/40 (85 %)** |
| Sans exemples + correction | 14/15 (93 %) | 13/15 (87 %) | 7/10 (70 %) | **34/40 (85 %)** |
| 3 exemples | 14/15 (93 %) | 13/15 (87 %) | 8/10 (80 %) | **35/40 (88 %)** |
| 3 exemples + correction | 14/15 (93 %) | 13/15 (87 %) | 8/10 (80 %) | **35/40 (88 %)** |

Observations :
- Les 3 exemples gagnent 1 question (34 → 35) ; sur 40 questions, c'est une tendance et non une preuve.
- La boucle de correction n'a sauvé aucune question : seules 2 requêtes ont produit une erreur SQL et le modèle a renvoyé la même requête.
- Erreurs restantes : confusion d'alias de tables (`T1`, `T2`), `NULL` confondu avec texte vide, question mal interprétée.

Analyse complète dans [rapport_final.md](rapport_final.md). Graphique : `comparaison.png`.

## Limites

- Une seule base (Chinook), 40 questions, un seul modèle évalué, SQLite uniquement : les résultats ne se généralisent pas automatiquement à d'autres bases.
- Jeu de test petit : une question change le score de 2,5 points, donc les écarts entre configurations ne sont pas statistiquement significatifs.
- Valeurs textuelles de la base en anglais (`'Brazil'`) alors que les questions sont en français.
- La boucle de correction est peu efficace : le modèle renvoie souvent la même requête après une erreur.
- L'exactitude d'exécution peut accepter une requête fausse qui donne par hasard le bon résultat, ou rejeter une requête correcte qui interprète autrement une question ambiguë.
- Les résultats d'évaluation correspondent au modèle local, pas au modèle en ligne (Groq).
- Pistes d'amélioration : *few-shot* dynamique (choisir les exemples les plus proches de la question), température > 0 ou consigne « ne répète pas la requête » lors d'une correction, évaluation sur d'autres bases (Spider), jeu de test plus grand.
- **Fine-tuning** (non réalisé) : entraîner un modèle (LoRA / QLoRA) sur des centaines de paires question/SQL vérifiées, avec jeux d'entraînement, validation et test séparés, puis le comparer au modèle de base avec les mêmes 40 questions.

## Structure du projet

```
├── app.py                Interface Streamlit (conversation, SQL généré, tableau, graphique)
├── pipeline.py           Génération → garde-fou → exécution → boucle de correction
├── generator.py          Prompt système, exemples few-shot, appel du LLM (ollama / Groq)
├── guard.py              Nettoyage du SQL + validation « SELECT uniquement »
├── executor.py           Exécution avec délai maximal + comparaison de résultats
├── db.py                 Connexion en lecture seule + extraction automatique du schéma
├── examples.py           Les 3 exemples few-shot (un par niveau de difficulté)
├── build_questions.py    Construit questions.json et vérifie chaque requête de référence
├── questions.json        Les 40 questions de test + requête SQL de référence
├── evaluate.py           Évalue 4 configurations sur les 40 questions
├── report.py             Génère rapport.md et comparaison.png
├── show_failures.py      Affiche les questions ratées
├── tests.py              30 tests automatiques (sans ollama)
├── results_*.json        Résultats bruts des 4 configurations (modèle qwen2.5-coder:7b)
├── rapport.md            Tableaux générés automatiquement
├── rapport_final.md      Rapport : choix techniques, analyse des erreurs, problèmes rencontrés
├── comparaison.png       Graphique des résultats
├── data/chinook.sqlite   Base Chinook (11 tables)
├── v1/, v2/              Résultats d'anciennes versions (historique)
└── requirements.txt      Dépendances aux versions figées
```

## Installation

Prérequis : **Python 3.12 à 3.14** (testé) et [Ollama](https://ollama.com/download) pour le mode local.

```bash
git clone https://github.com/walidmansour-sudo/AIproject.git
cd AIproject

python -m venv .venv
.venv\Scripts\activate           # Windows (PowerShell : .venv\Scripts\Activate.ps1)
source .venv/bin/activate        # Linux / macOS

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

ollama pull qwen2.5-coder:7b     # télécharge le modèle (une seule fois)
ollama list                      # vérifier qu'il est présent
```

Les versions de `requirements.txt` sont figées (`==`). **Streamlit >= 1.50 est indispensable** : avant, `width="stretch"` plante l'application.
Si `pip install` échoue, vérifier : `python --version`, être dans le dossier qui contient `requirements.txt`, utiliser `python -m pip`.

Vérification rapide : `python db.py` doit afficher le schéma puis `[OK] écriture refusée`.

## Utilisation

```bash
python -m streamlit run app.py        # interface web (http://localhost:8501)
python generator.py                   # test de génération sur une question, sans interface
python tests.py                       # 30 tests automatiques
python evaluate.py --config all       # évaluation complète (nécessite ollama, plusieurs minutes)
python evaluate.py --config few_shot --model qwen2.5-coder:7b   # une seule configuration
python report.py                      # rapport.md + comparaison.png
python show_failures.py few_shot      # détail des questions ratées
python evaluate.py --mock --config all   # test du banc d'évaluation avec un faux modèle (sans ollama)
```

Dans l'interface : barre latérale pour choisir le modèle, activer les 3 exemples, régler le nombre de corrections (0 à 2),
ou poser l'une des 40 questions de test (le résultat est alors comparé à la référence : ✅ identique / ❌ différent).

## Correspondance avec le sujet

| # | Exigence du sujet | Où |
|---|---|---|
| 1 | Base en lecture seule + schéma extrait automatiquement (tables, colonnes, clés) | `db.py` |
| 2 | 40 questions : 15 une table, 15 jointures, 10 regroupements/agrégats, avec requête de référence | `questions.json`, `build_questions.py` |
| 3 | Générer une requête depuis schéma + question ; refuser tout sauf SELECT | `generator.py`, `guard.py` |
| 4 | Exécuter et comparer au résultat de référence (exactitude d'exécution) | `executor.py`, `evaluate.py` |
| 5 | 3 exemples dans le prompt, puis boucle de correction (2 essais max) | `examples.py`, `pipeline.py` |
| 6 | Résultats par niveau, analyse des erreurs, interface | `report.py`, `rapport_final.md`, `app.py` |

« 2 essais au maximum » est interprété comme **2 corrections** après la première génération (3 tentatives au plus).

## Tests

`python tests.py` lance 30 tests automatiques, sans ollama (faux modèles) :

| Domaine | Tests | Ce qui est vérifié |
|---|---|---|
| Base de données | 4 | lecture seule, 11 tables, clés primaires et étrangères |
| Garde SELECT | 4 | requêtes valides acceptées, DELETE/DROP/UPDATE/INSERT/PRAGMA/multiples refusés |
| Exécution | 5 | résultat, message d'erreur, délai maximal, comparaison insensible aux alias et à l'ordre |
| Questions | 4 | 40 questions (15/15/10), références exécutables et non vides |
| Prompt et exemples | 4 | schéma dans le prompt, 3 exemples hors jeu de test, erreur renvoyée au modèle |
| Pipeline | 6 | succès, correction, 2 corrections maximum, requête interdite jamais exécutée |
| Évaluation | 3 | modèle parfait = 40/40, résultat faux détecté, 4 fichiers de résultats |

## Sécurité

Trois protections successives :
1. **`guard.py`** : une seule instruction, de type SELECT (les CTE `WITH … SELECT` sont acceptés), mots-clés d'écriture refusés même dans une sous-requête.
2. **Base ouverte en `mode=ro`** : même si le garde était contourné, toute écriture échoue.
3. **Délai maximal de 10 s** par requête (évite un produit cartésien accidentel).

Aucun secret dans le dépôt : la clé Groq vient d'une variable d'environnement ou des secrets Streamlit. Le modèle ne s'entraîne pas sur les questions des utilisateurs.

## Mise en ligne (facultatif)

1. Pousser le dépôt sur GitHub (avec `data/chinook.sqlite`, sans clé secrète).
2. Créer une clé gratuite sur [console.groq.com/keys](https://console.groq.com/keys).
3. Sur [share.streamlit.io](https://share.streamlit.io) : « New app », choisir le dépôt, fichier principal `app.py`.
4. Dans « Advanced settings » > « Secrets » :
   ```toml
   GROQ_API_KEY = "gsk_..."
   GROQ_MODEL = "llama-3.3-70b-versatile"
   ```
   (vérifier le nom du modèle sur [console.groq.com/docs/models](https://console.groq.com/docs/models) : les modèles gratuits changent).
5. Déployer. En ligne, l'application utilise Groq (limite de 15 questions par session) ; en local, elle utilise ollama. Le choix est automatique.

Les résultats d'évaluation correspondent au modèle local, pas au modèle en ligne.

## Licence et crédits

- Base de données : [Chinook](https://github.com/lerocha/chinook-database) (licence libre, voir son dépôt).
- Modèles : Qwen2.5-Coder (Alibaba Cloud) via Ollama ; Llama 3.3 (Meta) via Groq pour la variante en ligne.
- Projet réalisé en trio par Bouazizi Fadi, Gharsa Salim et Mansour Walid.
