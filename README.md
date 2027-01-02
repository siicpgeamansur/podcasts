# Podcasts

Écoute en ligne de synthèses audio pour la CPGE, classées par discipline (**ITC** et **SII**) et par année, et pour la seconde (**SNT**).

## Écouter en ligne

Accédez au lecteur audio interactif via **GitHub Pages** :
🎤🎧 **[Ouvrir le lecteur audio](https://siicpgeamansur.github.io/podcasts/)**

Le lecteur s'affiche en **thème noir** par défaut ; le bouton « Mode clair » en haut à droite bascule en thème clair (choix mémorisé dans le navigateur). À la fin d'un épisode, le suivant démarre automatiquement.

Chaque épisode a un **lien direct** : ajouter `#` suivi du nom du fichier sans extension, par exemple
[`https://siicpgeamansur.github.io/podcasts/#SII_2A_14_dynamique_PFD`](https://siicpgeamansur.github.io/podcasts/#SII_2A_14_dynamique_PFD).
Ces liens sont utilisés par la [page d'accueil du site](https://siicpgeamansur.github.io/?d=podcasts).
Les anciens liens (`#9_PFD`, `#SII_2A_11_dynamique_PFD`, `#SII_2A_10b_TdM`, `#slci`…) restent valides : le lecteur les redirige vers le nouveau nom.

## Nommage des fichiers

```text
audio/<TYPE>/<TYPE>_<ANNÉE>_<n>_<nom>.m4a
```

- `TYPE` : `ITC` ou `SII` (c'est aussi le sous-dossier) ;
- `ANNÉE` : `1A` (semestres 1 et 2) ou `2A` (semestres 3 et 4) ;
- `n` : numéro de l'épisode, **continu sur les deux années** (la 2e année reprend après le dernier numéro de 1re année), sans zéro devant et **sans « bis »** : un épisode inséré décale les numéros suivants (penser à ajouter l'ancien nom dans `ANCIENS` de `index.html` pour garder les liens) ;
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
- **2. Programmer proprement** (`ITC_1A_2_programmer_proprement.m4a`)
- **3. Chercher** (`ITC_1A_3_chercher.m4a`)
- **4. Boucles imbriquées et données** (`ITC_1A_4_boucles_imbriquees.m4a`)
- **5. Mémoire en Python** (`ITC_1A_5_memoire_python.m4a`)
- **6. Récursivité** (`ITC_1A_6_recursivite.m4a`)
- **7. Gloutons** (`ITC_1A_7_gloutons.m4a`)
- **8. Images** (`ITC_1A_8_images.m4a`)
- **9. Tris** (`ITC_1A_9_tris.m4a`)
- **10. Prouver et mesurer** (`ITC_1A_10_prouver_mesurer.m4a`)
- **11. Complexité d'un algorithme** (`ITC_1A_11_complexite.m4a`)
- **12. Les nombres** (`ITC_1A_12_representation_nombres.m4a`)
- **13. Graphes** (`ITC_1A_13_graphes.m4a`)
- **14. Graphes : le nombre de Dieu du Rubik's Cube** (`ITC_1A_14_nombre_de_Dieu_Rubik.m4a`)

#### 2e année
- **15. Bases de données (SQL)** (`ITC_2A_15_SQL.m4a`)
- **16. Tables de hachage** (`ITC_2A_16_tables_hachage.m4a`)
- **17. Programmation dynamique** (`ITC_2A_17_programmation_dynamique.m4a`)
- **18. Intelligence artificielle** (`ITC_2A_18_IA.m4a`)
- **19. Théorie des jeux (partie 1)** (`ITC_2A_19_theorie_des_jeux_1.m4a`)
- **20. Théorie des jeux (partie 2)** (`ITC_2A_20_theorie_des_jeux_2.m4a`)
- **21. Théorie des jeux (partie 3)** (`ITC_2A_21_theorie_des_jeux_3.m4a`)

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
- **4. Modélisation causale/acausale** (`SII_1A_4_causal_acausal.m4a`)
- **5. Outils géométriques** (`SII_1A_5_outils_geometriques.m4a`)
- **6. Cinématique** (`SII_1A_6_cinematique.m4a`)
- **7. Information numérique** (`SII_1A_7_information_numerique.m4a`)
- **8. Méthodes numériques** (`SII_1A_8_methodes_numeriques.m4a`)
- **9. Diagrammes d'états** (`SII_1A_9_diagrammes_etat.m4a`)
- **10. Transmissions** (`SII_1A_10_transmissions.m4a`)
- **11. Statique** (`SII_1A_11_statique.m4a`)
- **12. Frottement, hyperstatisme** (`SII_1A_12_frottement_hyperstatisme.m4a`)

#### 2e année
- **13. Théorie des mécanismes** (`SII_2A_13_theorie_mecanismes.m4a`)
- **14. Dynamique (PFD)** (`SII_2A_14_dynamique_PFD.m4a`)
- **15. Énergétique** (`SII_2A_15_energetique.m4a`)
- **16. Puissance et RdM** (`SII_2A_16_puissance_RdM.m4a`)
- **17. Intelligence artificielle** (`SII_2A_17_IA.m4a`)
- **18. SLCI : performances** (`SII_2A_18_SLCI_performances.m4a`)
- **19. SLCI : réglages instabilités** (`SII_2A_19_reglages_systemes_instables.m4a`)
- **20. SLCI : stabilité, FTBO et FTBF** (`SII_2A_20_stabilite_FTBO_FTBF.m4a`)
- **21. Poulies, courroies et palans** (`SII_2A_21_poulie_courroie_palan.m4a`)

#### Culture
- **Torseur** (`SII_culture_torseur.m4a`)
- **Capteurs** (`SII_culture_capteurs.m4a`)
- **Conversion électrique** (`SII_culture_conversion_electrique.m4a`)
- **Ingénieurs** (`SII_culture_ingenieurs.m4a`)
- **Incertitudes de mesure** (`SII_culture_incertitudes_mesure.m4a`)
- **Roulements** (`SII_culture_roulements.m4a`)
- **Circuits hydrauliques** (`SII_culture_circuits_hydrauliques.m4a`)

### SNT (seconde)

Un épisode par thème du programme de SNT, chacun terminé par un point de Python, un épisode sur les algorithmes, puis des hors-séries. Ils sont aussi sur la [page Podcasts du site SNT](https://siicpgeamansur.github.io/SNT/podcasts_snt.html).

#### Épisodes
- **1. Du code binaire au crash d’Ariane 5** · Penser comme une machine (bases) · Python : Variables, types de base (int, float, str, bool) et opérations simples (`Episode_01_Du_code_binaire_au_crash_d_Ariane_5.m4a`)
- **2. La réalité matérielle du réseau Internet** · Internet · Python : Listes / séquences ordonnées et indexation (`Episode_02_La_realite_materielle_du_reseau_Internet.m4a`)
- **3. Sous le capot du Web** · Le Web · Python : Chaînes de caractères (découpage avec split et recherche de sous-chaînes) (`Episode_03_Sous_le_capot_du_Web.m4a`)
- **4. Des horloges atomiques à notre point bleu** · Cartographie et GPS · Python : Conditions (if / elif / else) et booléens (`Episode_04_Des_horloges_atomiques_a_notre_point_bleu.m4a`)
- **5. Du fichier CSV au langage SQL** · Données structurées · Python : Dictionnaires (clés/valeurs) et boucle for simple (`Episode_05_Du_fichier_CSV_au_langage_SQL.m4a`)
- **6. Des photons aux pixels de nos smartphones** · Photographie numérique · Python : Tableaux 2D, tuples (R, V, B) et boucles for imbriquées (`Episode_06_Des_photons_aux_pixels_de_nos_smartphones.m4a`)
- **7. La théorie des graphes derrière le scroll** · Réseaux sociaux · Python : Boucle while et algorithmes sur graphes (exploration de proche en proche, degrés de séparation) (`Episode_07_La_theorie_des_graphes_derriere_le_scroll.m4a`)
- **8. L’informatique embarquée, des montres aux métros** · Objets connectés · Python : Fonctions (def, paramètres, return) (`Episode_08_L_informatique_embarquee_des_montres_aux_metros.m4a`)
- **9. La vraie mécanique derrière nos écrans** · Penser les algorithmes (avancé) · Python : Composition de fonctions, débogage, cas limites et efficacité algorithmique (recherche linéaire vs dichotomie) (`Episode_09_La_vraie_mecanique_derriere_nos_ecrans.m4a`)

#### Hors-séries
- **HS1. La réalité matérielle derrière nos écrans** · Le Rubik’s Cube · Notation des mouvements, non-commutativité, suite inverse, ordre d’une séquence, liste de coups et fonction d’inversion (`HorsSerie_01_La_realite_materielle_derriere_nos_ecrans.m4a`)
- **HS2. Ce que cache vraiment votre téléphone** · Physique et collisions dans les jeux vidéo · Lois de Newton, méthode d’Euler (60 i/s), boîtes englobantes, variables de position et de vitesse en boucle (`HorsSerie_02_Ce_que_cache_vraiment_votre_telephone.m4a`)
- **HS3. Le voyage physique d’une photo envoyée** · Équilibre des drones, avions et fusées · Boucle fermée, régulateur PID, fonction de contrôle d’erreur (`HorsSerie_03_Le_voyage_physique_d_une_photo_envoyee.m4a`)
- **HS4. Les probabilités derrière l’illusion d’intelligence** · IA, prédiction de texte et échecs · Chaînes de Markov, nombre de Shannon, minimax, dictionnaire de transitions (`HorsSerie_04_Les_probabilites_derriere_l_illusion_d_intelligence.m4a`)
- **HS5. Du capteur photo au fil d’actualité** · Shazam et reconnaissance musicale · Transformation de Fourier (FFT), spectrogramme, empreinte acoustique par pics indexée dans un dictionnaire (`HorsSerie_05_Du_capteur_photo_au_fil_d_actualite.m4a`)

## Ajouter un épisode

1. Déposer le fichier `.m4a` dans `audio/ITC/` ou `audio/SII/`, nommé selon la règle ci-dessus.
2. Dans `index.html`, copier une ligne `<li id="…" data-src="audio/…" data-title="…">` de la bonne rubrique et l'adapter (`id` = nom du fichier sans extension).
3. Ajouter l'épisode dans `catalogue.json` du dépôt [siicpgeamansur.github.io](https://github.com/siicpgeamansur/siicpgeamansur.github.io), puis régénérer la page d'accueil (`python3 outils/construire.py`).

## Structure du dépôt

Un site GitHub Pages est limité à 1 Go : les audios hors ITC et SII sont dans les dépôts `podcasts-improv` et `podcasts-culture`, et `index.html` les lit par leur adresse complète.

```text
.
├── index.html      lecteur audio (thème noir, option mode clair)
├── README.md
└── audio/
    ├── ITC/
    │   ├── ITC_1A_1_variables_boucles_fonctions.m4a
    │   ├── ITC_1A_2_programmer_proprement.m4a
    │   ├── ITC_1A_3_chercher.m4a
    │   ├── ITC_1A_4_boucles_imbriquees.m4a
    │   ├── ITC_1A_5_memoire_python.m4a
    │   ├── ITC_1A_6_recursivite.m4a
    │   ├── ITC_1A_7_gloutons.m4a
    │   ├── ITC_1A_8_images.m4a
    │   ├── ITC_1A_9_tris.m4a
    │   ├── ITC_1A_10_prouver_mesurer.m4a
    │   ├── ITC_1A_11_complexite.m4a
    │   ├── ITC_1A_12_representation_nombres.m4a
    │   ├── ITC_1A_13_graphes.m4a
    │   ├── ITC_1A_14_nombre_de_Dieu_Rubik.m4a
    │   ├── ITC_2A_15_SQL.m4a
    │   ├── ITC_2A_16_tables_hachage.m4a
    │   ├── ITC_2A_17_programmation_dynamique.m4a
    │   ├── ITC_2A_18_IA.m4a
    │   ├── ITC_2A_19_theorie_des_jeux_1.m4a
    │   ├── ITC_2A_20_theorie_des_jeux_2.m4a
    │   ├── ITC_2A_21_theorie_des_jeux_3.m4a
    │   ├── ITC_culture_informaticiens.m4a
    │   └── ITC_culture_IA_et_Python.m4a
    ├── SNT/
    │   ├── Episode_01_Du_code_binaire_au_crash_d_Ariane_5.m4a
    │   ├── Episode_02_La_realite_materielle_du_reseau_Internet.m4a
    │   ├── Episode_03_Sous_le_capot_du_Web.m4a
    │   ├── Episode_04_Des_horloges_atomiques_a_notre_point_bleu.m4a
    │   ├── Episode_05_Du_fichier_CSV_au_langage_SQL.m4a
    │   ├── Episode_06_Des_photons_aux_pixels_de_nos_smartphones.m4a
    │   ├── Episode_07_La_theorie_des_graphes_derriere_le_scroll.m4a
    │   ├── Episode_08_L_informatique_embarquee_des_montres_aux_metros.m4a
    │   ├── Episode_09_La_vraie_mecanique_derriere_nos_ecrans.m4a
    │   ├── HorsSerie_01_La_realite_materielle_derriere_nos_ecrans.m4a
    │   ├── HorsSerie_02_Ce_que_cache_vraiment_votre_telephone.m4a
    │   ├── HorsSerie_03_Le_voyage_physique_d_une_photo_envoyee.m4a
    │   ├── HorsSerie_04_Les_probabilites_derriere_l_illusion_d_intelligence.m4a
    │   └── HorsSerie_05_Du_capteur_photo_au_fil_d_actualite.m4a
    └── SII/
        ├── SII_introduction_SLCI.m4a
        ├── SII_introduction_mecanique.m4a
        ├── SII_1A_1_ACV.m4a
        ├── SII_1A_2_analyse_systemes.m4a
        ├── SII_1A_3_SLCI_modeliser.m4a
        ├── SII_1A_4_causal_acausal.m4a
        ├── SII_1A_5_outils_geometriques.m4a
        ├── SII_1A_6_cinematique.m4a
        ├── SII_1A_7_information_numerique.m4a
        ├── SII_1A_8_methodes_numeriques.m4a
        ├── SII_1A_9_diagrammes_etat.m4a
        ├── SII_1A_10_transmissions.m4a
        ├── SII_1A_11_statique.m4a
        ├── SII_1A_12_frottement_hyperstatisme.m4a
        ├── SII_2A_13_theorie_mecanismes.m4a
        ├── SII_2A_14_dynamique_PFD.m4a
        ├── SII_2A_15_energetique.m4a
        ├── SII_2A_16_puissance_RdM.m4a
        ├── SII_2A_17_IA.m4a
        ├── SII_2A_18_SLCI_performances.m4a
        ├── SII_2A_19_reglages_systemes_instables.m4a
        ├── SII_2A_20_stabilite_FTBO_FTBF.m4a
        ├── SII_2A_21_poulie_courroie_palan.m4a
        ├── SII_culture_torseur.m4a
        ├── SII_culture_capteurs.m4a
        ├── SII_culture_conversion_electrique.m4a
        ├── SII_culture_ingenieurs.m4a
        ├── SII_culture_incertitudes_mesure.m4a
        ├── SII_culture_roulements.m4a
        └── SII_culture_circuits_hydrauliques.m4a
```
