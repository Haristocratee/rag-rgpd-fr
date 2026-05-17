# 🔍 [Nom du projet] — Assistant Q&R intelligent sur [corpus]

> Système de **Retrieval-Augmented Generation (RAG)** en français permettant d'interroger
> en langage naturel un corpus de [🔧 À PERSONNALISER : ex. textes juridiques Légifrance / articles arXiv NLP / cours de Master].

![Python](https://img.shields.io/badge/Python-3.11-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange)
![LangChain](https://img.shields.io/badge/LangChain-🦜-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

<!-- 🔧 Ajoute ici un GIF de démo dès que l'app tourne. C'est la 1ère chose qu'un recruteur regarde. -->
![Démo](docs/demo.gif)

---

##  Sommaire
- [Le problème](#-le-problème)
- [Aperçu](#-aperçu)
- [Architecture](#️-architecture)
- [Stack technique](#️-stack-technique)
- [Le corpus](#-le-corpus)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Évaluation & résultats](#-évaluation--résultats)
- [Compétences mobilisées](#-compétences-mobilisées)
- [Limites & pistes d'amélioration](#️-limites--pistes-damélioration)
- [Structure du projet](#-structure-du-projet)

---

##  Le problème

<!-- 🔧 2-3 phrases. Quel problème concret ce projet résout ? Pourquoi ce corpus ? -->
[Ex. : Trouver une information précise dans un grand corpus de textes français demande
de longues recherches manuelles. Ce projet permet de poser une question en français
courant et d'obtenir une réponse sourcée, extraite directement des documents.]

---

##  Aperçu

-  Questions en **langage naturel français**
-  Réponses **sourcées** : chaque réponse cite les passages d'origine
-  Recherche sémantique (embeddings) plutôt que par mots-clés
-  LLM open-source, **aucune dépendance à une API payante**
-  Pipeline **évalué quantitativement** (voir Résultats)

---

##  Architecture

```
[Documents] → [Découpage en chunks] → [Embeddings] → [Vectorstore]
                                                          │
[Question utilisateur] → [Embedding] → [Recherche top-k] ─┘
                                          │
                                  [Contexte récupéré]
                                          │
                          [Prompt + contexte → LLM] → [Réponse sourcée]
```

<!--  Remplace ce schéma ASCII par un vrai diagramme (docs/architecture.png) — Claude peut t'en générer un. -->

**Flux RAG en 2 phases :**
1. **Indexation (hors-ligne)** : les documents sont découpés, vectorisés et stockés
2. **Inférence (temps réel)** : la question est vectorisée, les passages pertinents
   sont récupérés, puis transmis au LLM pour générer une réponse ancrée dans les sources

---

##  Stack technique

| Composant            | Choix                          | Pourquoi |
|----------------------|--------------------------------|----------|
| Orchestration        | LangChain                      | Standard RAG, modulaire |
| Embeddings           | 🔧 [ex. `Solon-embeddings-large` / `e5-mistral`] | Performant sur le français |
| Vectorstore          | 🔧 [ex. ChromaDB / FAISS]      | [🔧 justifie ton choix] |
| LLM                  | 🔧 [ex. Mistral-7B-Instruct]   | Open-source, bon en français |
| Interface            | 🔧 [ex. Gradio / Streamlit]    | Prototypage rapide |
| Langage              | Python 3.11                    | — |

---

##  Le corpus

<!-- 🔧 Section clé : montre ta rigueur data (apport certif Google). -->
- **Source** : [🔧 ex. Légifrance, export du Code du travail]
- **Volume** : [🔧 ex. ~1 200 articles, 3,4 Mo de texte]
- **Prétraitement** : [🔧 nettoyage, normalisation, suppression des doublons]

**Analyse exploratoire (EDA) :**
[🔧 Insère ici tes constats : distribution de la longueur des documents, qualité,
biais éventuels, choix de la taille de chunk justifié par cette analyse.]

---

##  Installation

```bash
# Cloner le dépôt
git clone https://github.com/HarryTegue/[nom-du-repo].git
cd [nom-du-repo]

# Environnement virtuel
python -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate

# Dépendances
pip install -r requirements.txt

# Variables d'environnement (si besoin)
cp .env.example .env
```

---

## Utilisation

```bash
# 1. Indexer le corpus (à faire une seule fois)
python src/index_corpus.py --data data/corpus/

# 2. Lancer l'interface
python src/app.py
```

Puis ouvrir `http://localhost:7860` et poser une question.

**Exemple :**
> ❓ *[🔧 question type adaptée à ton corpus]*
> 💡 *[🔧 réponse obtenue + sources citées]*

---

## 📈 Évaluation & résultats

<!-- 🔧 NE PAS inventer de chiffres. À remplir après l'étape d'évaluation. -->
Évaluation sur un jeu de **[ N] questions de test** rédigées manuellement.

**Performance de la récupération (retrieval) :**

| Métrique      | Valeur |
|---------------|--------|
| Recall@5      | 🔧     |
| MRR           | 🔧     |
| Hit Rate      | 🔧     |

**Qualité des réponses (génération) :**

| Métrique          | Valeur |
|-------------------|--------|
| Faithfulness      | 🔧     |
| Answer Relevancy  | 🔧     |
| Éval. humaine /20 | 🔧     |

**Performance système :** latence moyenne 🔧 s/requête.

>  *Ajoute un intervalle de confiance sur l'éval humaine — c'est là que ta rigueur
> stats (certif Google) se voit.*

---

##  Compétences mobilisées

Ce projet met en pratique deux certifications professionnelles :

**IBM Generative AI Engineering** *(Coursera, 2026)*
- Architecture LLM & préparation de données (cours 10)
- Modèles fondationnels pour le NLP (cours 11)
- Fondamentaux des agents IA, RAG & LangChain (cours 15-16)

**Google Advanced Data Analytics** *(Coursera, 2026)*
- Analyse exploratoire du corpus (cours « Go Beyond the Numbers »)
- Choix et validation des métriques d'évaluation (cours ML)

---

##  Limites & pistes d'amélioration

<!-- 🔧 Montre ton esprit critique : les recruteurs adorent. -->
- [🔧 ex. Le LLM peut halluciner sur des questions hors-corpus]
- [🔧 ex. Pas de gestion du multi-tour conversationnel]
- **À venir** : [🔧 reranking, chunking sémantique, déploiement (→ Projet 4)]

---

## 📁 Structure du projet

```
[nom-du-repo]/
├── data/
│   └── corpus/              # Documents sources
├── src/
│   ├── index_corpus.py      # Indexation : chunking + embeddings
│   ├── rag_pipeline.py      # Pipeline RAG (retrieval + génération)
│   ├── evaluate.py          # Évaluation quantitative
│   └── app.py               # Interface utilisateur
├── notebooks/
│   └── eda.ipynb            # Analyse exploratoire du corpus
├── docs/
│   ├── architecture.png
│   └── demo.gif
├── requirements.txt
├── .env.example
└── README.md
```

---

##  Licence & contact

Distribué sous licence MIT — voir [`LICENSE`](LICENSE).

**Harry Patrice TEGUE KEMGNE**
[🔧 Hugging Face](https://huggingface.co/HarryTegue) · [🔧 GitHub](https://github.com/HarryTegue) · [🔧 site portfolio]
