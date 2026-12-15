# Podcasts

Écoute en ligne de synthèses audio pour la CPGE, classées par discipline (**ITC** et **SII**) et par année.

## Écouter en ligne

Accédez au lecteur audio interactif via **GitHub Pages** :
🎤🎧 **[Ouvrir le lecteur audio](https://siicpgeamansur.github.io/podcasts/)**

Le lecteur s'affiche en **thème noir** par défaut ; le bouton « Mode clair » en haut à droite bascule en thème clair (choix mémorisé dans le navigateur). À la fin d'un épisode, le suivant démarre automatiquement.

Chaque épisode a un **lien direct** : ajouter `#` suivi du nom du fichier sans extension, par exemple
[`https://siicpgeamansur.github.io/podcasts/#SII_2A_11_dynamique_PFD`](https://siicpgeamansur.github.io/podcasts/#SII_2A_11_dynamique_PFD).
Ces liens sont utilisés par la [page d'accueil du site](https://siicpgeamansur.github.io/?d=podcasts).
Les anciens liens (`#9_PFD`, `#SII_2A_9_dynamique_PFD`, `#slci`, `#mecanique`…) restent valides : le lecteur les redirige vers le nouveau nom.

## Nommage des fichiers

```text
audio/<TYPE>/<TYPE>_<ANNÉE>_<n>_<nom>.m4a
```

- `TYPE` : `ITC` ou `SII` (c'est aussi le sous-dossier) ;
- `ANNÉE` : `1A` (semestres 1 et 2) ou `2A` (semestres 3 et 4) ;
- `n` : numéro de l'épisode, **continu sur les deux années** (la 2e année reprend après le dernier numéro de 1re année), sans zéro devant ;
- `nom` : nom court, sans accent ni espace.

Les épisodes sont numérotés dans l'ordre des programmes officiels :
[programme d'informatique commune (ITC)](https://cache.media.education.gouv.fr/file/SPE1-MEN-MESRI-4-2-2021/27/2/spe774_annexe_1373272.pdf)
et [programme de SII PCSI-PSI](https://www.upsti.fr/static/public/espace-etudiants/programmes/2021/PSI/PSI_SciencesIndustrielles.pdf).

Hors série et hors année :

- épisodes de culture : `<TYPE>_culture_<nom>.m4a` ;
- introductions SII : `SII_introduction_<nom>.m4a`.

## Épisodes

### ITC (Informatique pour tous)

#### 1re année
- **1. Variables, boucles, fonctions** (`ITC_1A_1_variables_boucles_fonctions.m4a`)
- **2. Chercher** (`ITC_1A_2_chercher.m4a`)
- **3. Boucles imbriquées et données** (`ITC_1A_3_boucles_imbriquees.m4a`)
- **4. Récursivité** (`ITC_1A_4_recursivite.m4a`)
- **5. Gloutons** (`ITC_1A_5_gloutons.m4a`)
- **6. Images** (`ITC_1A_6_images.m4a`)
- **7. Tris** (`ITC_1A_7_tris.m4a`)
- **8. Prouver et mesurer** (`ITC_1A_8_prouver_mesurer.m4a`)
- **9. Les nombres** (`ITC_1A_9_representation_nombres.m4a`)
- **10. Graphes** (`ITC_1A_10_graphes.m4a`)

#### 2e année
- **11. Bases de données (SQL)** (`ITC_2A_11_SQL.m4a`)
- **12. Tables de hachage** (`ITC_2A_12_tables_hachage.m4a`)
- **13. Programmation dynamique** (`ITC_2A_13_programmation_dynamique.m4a`)
- **14. Intelligence artificielle** (`ITC_2A_14_IA.m4a`)
- **15. Théorie des jeux (partie 1)** (`ITC_2A_15_theorie_des_jeux_1.m4a`)
- **16. Théorie des jeux (partie 2)** (`ITC_2A_16_theorie_des_jeux_2.m4a`)
- **17. Théorie des jeux (partie 3)** (`ITC_2A_17_theorie_des_jeux_3.m4a`)

#### Culture
- **Informaticiens** (`ITC_culture_informaticiens.m4a`)
- **IA et programmation Python** (`ITC_culture_IA_et_Python.m4a`)

### SII (Sciences industrielles de l'ingénieur)

#### Introductions
- **Introduction SLCI** (`SII_introduction_SLCI.m4a`)
- **Introduction Mécanique** (`SII_introduction_mecanique.m4a`)

#### 1re année
- **1. Analyse du cycle de vie** (`SII_1A_1_ACV.m4a`)
- **2. Analyse des systèmes** (`SII_1A_2_analyse_systemes.m4a`)
- **3. SLCI : modéliser** (`SII_1A_3_SLCI_modeliser.m4a`)
- **4. Outils géométriques** (`SII_1A_4_outils_geometriques.m4a`)
- **5. Cinématique** (`SII_1A_5_cinematique.m4a`)
- **6. Information numérique** (`SII_1A_6_information_numerique.m4a`)
- **7. Diagrammes d'états** (`SII_1A_7_diagrammes_etat.m4a`)
- **8. Transmissions** (`SII_1A_8_transmissions.m4a`)
- **9. Statique** (`SII_1A_9_statique.m4a`)
- **10. Frottement, hyperstatisme** (`SII_1A_10_frottement_hyperstatisme.m4a`)

#### 2e année
- **11. Dynamique (PFD)** (`SII_2A_11_dynamique_PFD.m4a`)
- **12. Énergétique** (`SII_2A_12_energetique.m4a`)
- **13. Puissance et RdM** (`SII_2A_13_puissance_RdM.m4a`)
- **14. Intelligence artificielle** (`SII_2A_14_IA.m4a`)
- **15. SLCI : performances** (`SII_2A_15_SLCI_performances.m4a`)

#### Culture
- **Torseur** (`SII_culture_torseur.m4a`)
- **Capteurs** (`SII_culture_capteurs.m4a`)
- **Conversion électrique** (`SII_culture_conversion_electrique.m4a`)
- **Ingénieurs** (`SII_culture_ingenieurs.m4a`)
- **Incertitudes de mesure** (`SII_culture_incertitudes_mesure.m4a`)

## Ajouter un épisode

1. Déposer le fichier `.m4a` dans `audio/ITC/` ou `audio/SII/`, nommé selon la règle ci-dessus.
2. Dans `index.html`, copier une ligne `<li id="…" data-src="audio/…" data-title="…">` de la bonne rubrique et l'adapter (`id` = nom du fichier sans extension).
3. Ajouter l'épisode dans `catalogue.json` du dépôt [siicpgeamansur.github.io](https://github.com/siicpgeamansur/siicpgeamansur.github.io), puis régénérer la page d'accueil (`python3 outils/construire.py`).

## Structure du dépôt

```text
.
├── index.html      lecteur audio (thème noir, option mode clair)
├── README.md
└── audio/
    ├── ITC/
    │   ├── ITC_1A_1_variables_boucles_fonctions.m4a
    │   ├── ITC_1A_2_chercher.m4a
    │   ├── ITC_1A_3_boucles_imbriquees.m4a
    │   ├── ITC_1A_4_recursivite.m4a
    │   ├── ITC_1A_5_gloutons.m4a
    │   ├── ITC_1A_6_images.m4a
    │   ├── ITC_1A_7_tris.m4a
    │   ├── ITC_1A_8_prouver_mesurer.m4a
    │   ├── ITC_1A_9_representation_nombres.m4a
    │   ├── ITC_1A_10_graphes.m4a
    │   ├── ITC_2A_11_SQL.m4a
    │   ├── ITC_2A_12_tables_hachage.m4a
    │   ├── ITC_2A_13_programmation_dynamique.m4a
    │   ├── ITC_2A_14_IA.m4a
    │   ├── ITC_2A_15_theorie_des_jeux_1.m4a
    │   ├── ITC_2A_16_theorie_des_jeux_2.m4a
    │   ├── ITC_2A_17_theorie_des_jeux_3.m4a
    │   ├── ITC_culture_informaticiens.m4a
    │   └── ITC_culture_IA_et_Python.m4a
    └── SII/
        ├── SII_introduction_SLCI.m4a
        ├── SII_introduction_mecanique.m4a
        ├── SII_1A_1_ACV.m4a
        ├── SII_1A_2_analyse_systemes.m4a
        ├── SII_1A_3_SLCI_modeliser.m4a
        ├── SII_1A_4_outils_geometriques.m4a
        ├── SII_1A_5_cinematique.m4a
        ├── SII_1A_6_information_numerique.m4a
        ├── SII_1A_7_diagrammes_etat.m4a
        ├── SII_1A_8_transmissions.m4a
        ├── SII_1A_9_statique.m4a
        ├── SII_1A_10_frottement_hyperstatisme.m4a
        ├── SII_2A_11_dynamique_PFD.m4a
        ├── SII_2A_12_energetique.m4a
        ├── SII_2A_13_puissance_RdM.m4a
        ├── SII_2A_14_IA.m4a
        ├── SII_2A_15_SLCI_performances.m4a
        ├── SII_culture_torseur.m4a
        ├── SII_culture_capteurs.m4a
        ├── SII_culture_conversion_electrique.m4a
        ├── SII_culture_ingenieurs.m4a
        └── SII_culture_incertitudes_mesure.m4a
```
