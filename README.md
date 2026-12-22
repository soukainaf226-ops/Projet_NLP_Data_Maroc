NLP Tutorials – Extraction, Preprocessing & Features (data.gov.ma)
Projet pédagogique original en 3 notebooks Jupyter.
Source de données obligatoire : Portail Open Data du Maroc – data.gov.ma
Jeu principal utilisé :
Liste des établissements scolaires publics (noms, adresses, villes, régions…)
Structure
```
nlp-data-gov-ma/
nlp-data-gov-ma/
nlp-data-gov-ma/
nlp-data-gov-ma/
├── README.md
├── requirements.txt
├── data/                  # données téléchargées automatiquement
└── notebooks/
├── Tuto_01_data_extraction.ipynb
├── Tuto_02_text_preprocessing_eda.ipynb
└── Tuto_03_text_to_features.ipynb
```

## Installation

```bash
pip install -r requirements.txt
python -m nltk.downloader punkt stopwords wordnet averaged\\\\\\\_perceptron\\\\\\\_tagger
```
Lancement
```bash
jupyter notebook notebooks/
```
Contenu
Tuto_01_data_extraction – Chargement depuis data.gov.ma, PDF, Word, JSON, HTML, regex, scraping
Tuto_02_text_preprocessing_eda – Nettoyage, tokenisation, stemming, lemmatisation, EDA
Tuto_03_text_to_features – One-hot, CountVectorizer, N-grams, TF-IDF, Hashing, Word2Vec
Code 100 % original. Aucun extrait du livre Natural Language Processing Recipes n’a été copié.
