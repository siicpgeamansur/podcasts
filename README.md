# Podcasts

Écoute en ligne de synthèses et notes audio classées par thématique (**ITC** et **SII**), incluant une série de cours **SII** prévue sur 12 épisodes.

## Écouter en ligne

Accédez au lecteur audio interactif via **GitHub Pages** :
🎤🎧 **[Ouvrir le lecteur audio](https://siicpgeamansur.github.io/podcasts/)**

Le lecteur s'affiche en **thème noir** par défaut ; le bouton « Mode clair » en haut à droite bascule en thème clair (choix mémorisé dans le navigateur).

Chaque épisode a un **lien direct** : ajouter `#` suivi du nom du fichier sans extension, par exemple
[`https://siicpgeamansur.github.io/podcasts/#9_PFD`](https://siicpgeamansur.github.io/podcasts/#9_PFD).
Ces liens sont utilisés par la [page d'accueil du site](https://siicpgeamansur.github.io/?d=podcasts).

## Pistes par thématique

### ITC (Informatique pour tous)
* **Programmation dynamique** (`Programmation_dynamique.m4a`)
* **Théorie des jeux** (`Theorie_des_jeux.m4a`)
* **IA** (`IA.m4a`)
* **SQL** (`SQL.m4a`)

### SII (Sciences industrielles de l'ingénieur)

#### Présentations générales
* **Présentation SLCI** (`slci.m4a`)
* **Présentation Mécanique** (`mecanique.m4a`)

#### Série de cours SII (8 épisodes publiés sur 12)
* Épisodes 1 à 4 (analyse des systèmes, outils géométriques, cinématique, transmissions) : *à venir*
* **Épisode 5 — Statique** (`5_statique.m4a`)
* **Épisode 6 — Frottement, hyperstatisme** (`6_frottements_hyperstatisme.m4a`)
* **Épisode 7 — Information numérique** (`7_info_num.m4a`)
* **Épisode 8 — SLCI : modéliser** (`8_SLCI_modeliser.m4a`)
* **Épisode 9 — Dynamique (PFD)** (`9_PFD.m4a`)
* **Épisode 10 — Énergétique** (`10_energetique.m4a`)
* **Épisode 11 — Puissance et RdM** (`11_puissance_RdM.m4a`)
* **Épisode 12 — SLCI : performances** (`12_SLCI_perf.m4a`)

## Ajouter un épisode

1. Déposer le fichier `.m4a` à la racine du dépôt.
2. Dans `index.html`, ajouter (ou débloquer) la ligne `<li data-src="…" data-title="…">` correspondante.
3. Ajouter l'épisode dans `catalogue.json` du dépôt [siicpgeamansur.github.io](https://github.com/siicpgeamansur/siicpgeamansur.github.io), puis régénérer la page d'accueil (`python3 outils/construire.py`).

## Structure du dépôt

```text
.
├── index.html                      lecteur audio (thème noir, option mode clair)
├── README.md
├── Programmation_dynamique.m4a     ITC
├── Theorie_des_jeux.m4a            ITC
├── IA.m4a                          ITC
├── SQL.m4a                         ITC
├── slci.m4a                        SII, présentation
├── mecanique.m4a                   SII, présentation
├── 5_statique.m4a                  SII, épisode 5
├── 6_frottements_hyperstatisme.m4a SII, épisode 6
├── 7_info_num.m4a                  SII, épisode 7
├── 8_SLCI_modeliser.m4a            SII, épisode 8
├── 9_PFD.m4a                       SII, épisode 9
├── 10_energetique.m4a              SII, épisode 10
├── 11_puissance_RdM.m4a            SII, épisode 11
└── 12_SLCI_perf.m4a                SII, épisode 12
```
