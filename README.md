<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bibliothèque Audio - Podcasts</title>
  <meta name="description" content="Podcasts de synthèse pour la CPGE : ITC (1re année S1-S2, 2e année S3) et série de cours SII en 12 épisodes (1re et 2e année).">
  <script>(function(){try{if(localStorage.getItem('podcasts-theme')==='light')document.documentElement.setAttribute('data-theme','light');}catch(e){}})();</script>
  <style>
    /* Thème noir intense par défaut ; le mode clair est une option mémorisée */
    :root {
      color-scheme: dark;
      --bg: #000000;
      --card: #0a0a0a;
      --inset: #000000;
      --line: #1c1c1c;
      --text: #f5f5f5;
      --muted: #8c8c8c;
      --accent: #38bdf8;
      --accent-soft: rgba(56, 189, 248, 0.14);
      --itc: #a5b4fc;
      --itc-soft: rgba(129, 140, 248, 0.12);
      --sii: #34d399;
      --sii-soft: rgba(52, 211, 153, 0.12);
      --error: #f87171;
      --hover: #161616;
      --locked: rgba(255, 255, 255, 0.03);
      --shadow: 0 0 0 1px var(--line), 0 12px 30px rgba(0, 0, 0, 0.6);
    }

    [data-theme="light"] {
      color-scheme: light;
      --bg: #f4f5f7;
      --card: #ffffff;
      --inset: #f4f5f7;
      --line: #e3e5e8;
      --text: #111111;
      --muted: #5f6670;
      --accent: #0369a1;
      --accent-soft: rgba(3, 105, 161, 0.10);
      --itc: #4338ca;
      --itc-soft: rgba(67, 56, 202, 0.08);
      --sii: #047857;
      --sii-soft: rgba(4, 120, 87, 0.08);
      --error: #b91c1c;
      --hover: #eef0f3;
      --locked: rgba(0, 0, 0, 0.03);
      --shadow: 0 0 0 1px var(--line), 0 6px 18px rgba(0, 0, 0, 0.06);
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      margin: 0;
      padding: 28px 20px 36px;
      min-height: 100vh;
      transition: background-color 0.2s, color 0.2s;
    }

    .app-wrapper {
      max-width: 1080px;
      margin: 0 auto;
    }

    .top-panel {
      background-color: var(--card);
      border-radius: 16px;
      padding: 24px 28px;
      box-shadow: var(--shadow);
      margin-bottom: 24px;
    }

    .head {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
    }

    .tools {
      display: flex;
      gap: 8px;
      flex-shrink: 0;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font: inherit;
      font-size: 0.85rem;
      color: var(--text);
      background-color: transparent;
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 6px 12px;
      cursor: pointer;
      text-decoration: none;
      transition: background-color 0.2s;
    }

    .btn:hover {
      background-color: var(--hover);
    }

    .btn svg {
      width: 16px;
      height: 16px;
    }

    .sun { display: none; }
    [data-theme="light"] .sun { display: block; }
    [data-theme="light"] .moon { display: none; }

    h1 {
      font-size: 1.5rem;
      margin: 0 0 4px 0;
    }

    .subtitle {
      color: var(--muted);
      font-size: 0.92rem;
      margin: 0 0 18px 0;
    }

    .now-playing {
      background-color: var(--inset);
      border: 1px solid var(--line);
      padding: 16px 18px;
      border-radius: 12px;
    }

    .now-playing-label {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--accent);
      margin-bottom: 4px;
    }

    #current-title {
      font-weight: 600;
      font-size: 1.02rem;
      margin-bottom: 12px;
    }

    #status-msg {
      font-size: 0.85rem;
      color: var(--error);
      margin-top: 8px;
      min-height: 1.2em;
    }

    audio {
      width: 100%;
    }

    .columns {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 24px;
      align-items: start;
    }

    @media (max-width: 820px) {
      .columns {
        grid-template-columns: 1fr;
      }
    }

    .column-card {
      background-color: var(--card);
      border-radius: 16px;
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .column-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 14px;
      border-radius: 10px;
      margin-bottom: 14px;
      font-weight: 700;
      font-size: 0.95rem;
    }

    .column-header.itc {
      color: var(--itc);
      background-color: var(--itc-soft);
      border-left: 4px solid var(--itc);
    }

    .column-header.sii {
      color: var(--sii);
      background-color: var(--sii-soft);
      border-left: 4px solid var(--sii);
    }

    .count-pill {
      font-size: 0.78rem;
      font-weight: 600;
      opacity: 0.9;
    }

    .sub-label {
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--muted);
      margin: 16px 0 6px 4px;
    }

    .sub-label:first-of-type {
      margin-top: 4px;
    }

    .playlist {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .playlist li {
      padding: 11px 14px;
      border-radius: 10px;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      transition: background-color 0.2s;
      border-bottom: 1px solid var(--line);
    }

    .playlist li:last-child {
      border-bottom: none;
    }

    .playlist li:focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: -2px;
    }

    .playlist li:hover {
      background-color: var(--hover);
    }

    .playlist li.active {
      background-color: var(--accent-soft);
      color: var(--accent);
      font-weight: 600;
    }

    .track-title {
      display: block;
      font-weight: 500;
    }

    .track-sub {
      display: block;
      font-size: 0.76rem;
      color: var(--muted);
      font-weight: 400;
      margin-top: 3px;
      line-height: 1.35;
    }

    .duration {
      font-size: 0.8rem;
      color: var(--muted);
      flex-shrink: 0;
      text-align: right;
    }

    .secret-footer {
      margin-top: 44px;
      display: flex;
      justify-content: center;
    }

    .flag-secret {
      background: transparent;
      border: 1px solid transparent;
      border-radius: 6px;
      padding: 4px;
      cursor: pointer;
      opacity: 0.16;
      transition: opacity 0.25s, transform 0.2s, border-color 0.25s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .flag-secret:hover,
    .flag-secret:focus-visible,
    .flag-secret.active {
      opacity: 0.95;
      border-color: var(--line);
      transform: scale(1.05);
      outline: none;
    }

    .flag-secret svg {
      width: 26px;
      height: 16px;
      display: block;
      border-radius: 2px;
    }
  </style>
</head>
<body>

  <div class="app-wrapper">
    <div class="top-panel">
      <div class="head">
        <div>
          <h1>Podcasts</h1>
          <p class="subtitle">ITC à gauche, SII à droite · 1re et 2e année</p>
        </div>
        <div class="tools">
          <a class="btn" href="https://siicpgeamansur.github.io/" title="Toutes les pages du site">← Catalogue</a>
          <button class="btn" id="theme" type="button" aria-pressed="false" aria-label="Passer en mode clair" title="Passer en mode clair">
            <svg class="moon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 12.8A9 9 0 1 1 11.2 3a7 7 0 0 0 9.8 9.8z"/></svg>
            <svg class="sun" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg>
            <span id="theme-label">Mode clair</span>
          </button>
        </div>
      </div>

      <div class="now-playing">
        <div class="now-playing-label">Lecture en cours</div>
        <div id="current-title">ITC 1A (S1) — 1. Variables, boucles, fonctions</div>
        <audio id="audio-player" src="audio/ITC/ITC_1A_1_variables_boucles_fonctions.m4a" controls preload="metadata"></audio>
        <div id="status-msg"></div>
      </div>
    </div>

    <div class="columns" id="columns">
      <!-- Colonne ITC (fichiers dans audio/ITC/) -->
      <section class="column-card" aria-label="Podcasts ITC">
        <div class="column-header itc">
          <span>ITC</span>
          <span class="count-pill">14 épisodes + 2 culture</span>
        </div>

        <div class="sub-label">1re année · Semestre 1 (S1)</div>
        <ul class="playlist">
          <li id="ITC_1A_1_variables_boucles_fonctions" data-src="audio/ITC/ITC_1A_1_variables_boucles_fonctions.m4a" data-title="ITC 1A (S1) — 1. Variables, boucles, fonctions" tabindex="0" role="button">
            <div>
              <span class="track-title">1. Variables, boucles, fonctions</span>
              <span class="track-sub">Langage Python (annexe) · S1</span>
            </div>
            <span class="duration">20 min</span>
          </li>
          <li id="ITC_1A_2_chercher" data-src="audio/ITC/ITC_1A_2_chercher.m4a" data-title="ITC 1A (S1) — 2. Chercher" tabindex="0" role="button">
            <div>
              <span class="track-title">2. Chercher</span>
              <span class="track-sub">Recherche séquentielle, dictionnaire, dichotomie, exponentiation rapide · S1</span>
            </div>
            <span class="duration">16 min</span>
          </li>
          <li id="ITC_1A_3_boucles_imbriquees" data-src="audio/ITC/ITC_1A_3_boucles_imbriquees.m4a" data-title="ITC 1A (S1) — 3. Boucles imbriquées et données" tabindex="0" role="button">
            <div>
              <span class="track-title">3. Boucles imbriquées et données</span>
              <span class="track-sub">Structures séquentielles, modules et bibliothèques · S1</span>
            </div>
            <span class="duration">13 min</span>
          </li>
          <li id="ITC_1A_4_recursivite" data-src="audio/ITC/ITC_1A_4_recursivite.m4a" data-title="ITC 1A (S1) — 4. Récursivité" tabindex="0" role="button">
            <div>
              <span class="track-title">4. Récursivité</span>
              <span class="track-sub">Fonctions récursives · S1</span>
            </div>
            <span class="duration">22 min</span>
          </li>
          <li id="ITC_1A_5_gloutons" data-src="audio/ITC/ITC_1A_5_gloutons.m4a" data-title="ITC 1A (S1) — 5. Gloutons" tabindex="0" role="button">
            <div>
              <span class="track-title">5. Gloutons</span>
              <span class="track-sub">Algorithmes gloutons · S1</span>
            </div>
            <span class="duration">20 min</span>
          </li>
          <li id="ITC_1A_6_images" data-src="audio/ITC/ITC_1A_6_images.m4a" data-title="ITC 1A (S1) — 6. Images" tabindex="0" role="button">
            <div>
              <span class="track-title">6. Images</span>
              <span class="track-sub">Matrices de pixels et images · S1</span>
            </div>
            <span class="duration">17 min</span>
          </li>
          <li id="ITC_1A_7_tris" data-src="audio/ITC/ITC_1A_7_tris.m4a" data-title="ITC 1A (S1) — 7. Tris" tabindex="0" role="button">
            <div>
              <span class="track-title">7. Tris</span>
              <span class="track-sub">Tris par insertion, sélection, fusion, rapide, comptage · S1</span>
            </div>
            <span class="duration">17 min</span>
          </li>
        </ul>

        <div class="sub-label">1re année · Semestre 2 (S2)</div>
        <ul class="playlist">
          <li id="ITC_1A_8_prouver_mesurer" data-src="audio/ITC/ITC_1A_8_prouver_mesurer.m4a" data-title="ITC 1A (S2) — 8. Prouver et mesurer" tabindex="0" role="button">
            <div>
              <span class="track-title">8. Prouver et mesurer</span>
              <span class="track-sub">Méthodes de programmation et analyse des algorithmes · S2</span>
            </div>
            <span class="duration">25 min</span>
          </li>
          <li id="ITC_1A_9_representation_nombres" data-src="audio/ITC/ITC_1A_9_representation_nombres.m4a" data-title="ITC 1A (S2) — 9. Les nombres" tabindex="0" role="button">
            <div>
              <span class="track-title">9. Les nombres</span>
              <span class="track-sub">Représentation des nombres · S2</span>
            </div>
            <span class="duration">21 min</span>
          </li>
          <li id="ITC_1A_10_graphes" data-src="audio/ITC/ITC_1A_10_graphes.m4a" data-title="ITC 1A (S2) — 10. Graphes" tabindex="0" role="button">
            <div>
              <span class="track-title">10. Graphes</span>
              <span class="track-sub">Bases des graphes, plus courts chemins · S2</span>
            </div>
            <span class="duration">16 min</span>
          </li>
        </ul>

        <div class="sub-label">2e année · Semestre 3 (S3)</div>
        <ul class="playlist">
          <li id="ITC_2A_1_programmation_dynamique" data-src="audio/ITC/ITC_2A_1_programmation_dynamique.m4a" data-title="ITC 2A (S3) — 1. Programmation dynamique" tabindex="0" role="button">
            <div>
              <span class="track-title">1. Programmation dynamique</span>
              <span class="track-sub">Synthèse du chapitre · S3</span>
            </div>
            <span class="duration">23 min</span>
          </li>
          <li id="ITC_2A_2_theorie_des_jeux" data-src="audio/ITC/ITC_2A_2_theorie_des_jeux.m4a" data-title="ITC 2A (S3) — 2. Théorie des jeux" tabindex="0" role="button">
            <div>
              <span class="track-title">2. Théorie des jeux</span>
              <span class="track-sub">Synthèse du chapitre · S3</span>
            </div>
            <span class="duration">30 min</span>
          </li>
          <li id="ITC_2A_3_IA" data-src="audio/ITC/ITC_2A_3_IA.m4a" data-title="ITC 2A (S3) — 3. Intelligence artificielle" tabindex="0" role="button">
            <div>
              <span class="track-title">3. Intelligence artificielle</span>
              <span class="track-sub">Synthèse du chapitre · S3</span>
            </div>
            <span class="duration">21 min</span>
          </li>
          <li id="ITC_2A_4_SQL" data-src="audio/ITC/ITC_2A_4_SQL.m4a" data-title="ITC 2A (S3) — 4. Bases de données (SQL)" tabindex="0" role="button">
            <div>
              <span class="track-title">4. Bases de données (SQL)</span>
              <span class="track-sub">Synthèse du chapitre · S3</span>
            </div>
            <span class="duration">27 min</span>
          </li>
        </ul>

        <div class="sub-label">Culture</div>
        <ul class="playlist">
          <li id="ITC_culture_informaticiens" data-src="audio/ITC/ITC_culture_informaticiens.m4a" data-title="ITC — Culture : Informaticiens" tabindex="0" role="button">
            <div>
              <span class="track-title">Informaticiens</span>
              <span class="track-sub">Culture ITC</span>
            </div>
            <span class="duration">18 min</span>
          </li>
          <li id="ITC_culture_IA_et_Python" data-src="audio/ITC/ITC_culture_IA_et_Python.m4a" data-title="ITC — Culture : IA et programmation Python" tabindex="0" role="button">
            <div>
              <span class="track-title">IA et programmation Python</span>
              <span class="track-sub">Débat · Culture ITC</span>
            </div>
            <span class="duration">M4A</span>
          </li>
        </ul>
      </section>

      <!-- Colonne SII (fichiers dans audio/SII/) -->
      <section class="column-card" aria-label="Podcasts SII">
        <div class="column-header sii">
          <span>SII</span>
          <span class="count-pill">12 cours + 6 hors série</span>
        </div>

        <div class="sub-label">Présentation générale</div>
        <ul class="playlist">
          <li id="SII_presentation_SLCI" data-src="audio/SII/SII_presentation_SLCI.m4a" data-title="SII — Présentation SLCI" tabindex="0" role="button">
            <div>
              <span class="track-title">Présentation SLCI</span>
              <span class="track-sub">Présentation générale du domaine SLCI</span>
            </div>
            <span class="duration">19 min</span>
          </li>
        </ul>

        <div class="sub-label">Série de cours · 1re année (épisodes 1 à 8)</div>
        <ul class="playlist">
          <li id="SII_1A_1_analyse_systemes" data-src="audio/SII/SII_1A_1_analyse_systemes.m4a" data-title="SII 1A (1/12) — Analyse des systèmes" tabindex="0" role="button">
            <div>
              <span class="track-title">1. Analyse des systèmes</span>
              <span class="track-sub">Matière d&#x27;œuvre, chaînes, exigences · SysML, écarts, modèles</span>
            </div>
            <span class="duration">16 min</span>
          </li>
          <li id="SII_1A_2_outils_geometriques" data-src="audio/SII/SII_1A_2_outils_geometriques.m4a" data-title="SII 1A (2/12) — Outils géométriques" tabindex="0" role="button">
            <div>
              <span class="track-title">2. Outils géométriques</span>
              <span class="track-sub">Projection, produit scalaire, moment · Produit vectoriel, torseurs</span>
            </div>
            <span class="duration">22 min</span>
          </li>
          <li id="SII_1A_3_cinematique" data-src="audio/SII/SII_1A_3_cinematique.m4a" data-title="SII 1A (3/12) — Cinématique" tabindex="0" role="button">
            <div>
              <span class="track-title">3. Cinématique</span>
              <span class="track-sub">Liaisons, V = rω, composition · Torseur cinématique, RSG, CIR, accélération</span>
            </div>
            <span class="duration">25 min</span>
          </li>
          <li id="SII_1A_4_transmissions" data-src="audio/SII/SII_1A_4_transmissions.m4a" data-title="SII 1A (4/12) — Transmissions" tabindex="0" role="button">
            <div>
              <span class="track-title">4. Transmissions</span>
              <span class="track-sub">Engrenages, vis-écrou, crémaillère · Trains épicycloïdaux, loi entrée-sortie</span>
            </div>
            <span class="duration">25 min</span>
          </li>
          <li id="SII_1A_5_statique" data-src="audio/SII/SII_1A_5_statique.m4a" data-title="SII 1A (5/12) — Statique" tabindex="0" role="button">
            <div>
              <span class="track-title">5. Statique</span>
              <span class="track-sub">PFS, leviers, centre de gravité · Stratégie d&#x27;isolement, stabilité</span>
            </div>
            <span class="duration">15 min</span>
          </li>
          <li id="SII_1A_6_frottement_hyperstatisme" data-src="audio/SII/SII_1A_6_frottement_hyperstatisme.m4a" data-title="SII 1A (6/12) — Frottement, hyperstatisme" tabindex="0" role="button">
            <div>
              <span class="track-title">6. Frottement, hyperstatisme</span>
              <span class="track-sub">Coulomb, arc-boutement · Degré h, liaisons équivalentes</span>
            </div>
            <span class="duration">23 min</span>
          </li>
          <li id="SII_1A_7_information_numerique" data-src="audio/SII/SII_1A_7_information_numerique.m4a" data-title="SII 1A (7/12) — Information numérique" tabindex="0" role="button">
            <div>
              <span class="track-title">7. Information numérique</span>
              <span class="track-sub">Binaire, logique, machines à états · CAN, Shannon, Gray, réseaux</span>
            </div>
            <span class="duration">25 min</span>
          </li>
          <li id="SII_1A_8_SLCI_modeliser" data-src="audio/SII/SII_1A_8_SLCI_modeliser.m4a" data-title="SII 1A (8/12) — SLCI : modéliser" tabindex="0" role="button">
            <div>
              <span class="track-title">8. SLCI : modéliser</span>
              <span class="track-sub">Boucle fermée, Laplace, 1er ordre · 2e ordre, Bode, identification</span>
            </div>
            <span class="duration">18 min</span>
          </li>
        </ul>

        <div class="sub-label">Série de cours · 2e année (épisodes 9 à 12)</div>
        <ul class="playlist">
          <li id="SII_2A_9_dynamique_PFD" data-src="audio/SII/SII_2A_9_dynamique_PFD.m4a" data-title="SII 2A (9/12) — Dynamique (PFD)" tabindex="0" role="button">
            <div>
              <span class="track-title">9. Dynamique (PFD)</span>
              <span class="track-sub">PFD, moment d&#x27;inertie, Huygens · Matrice d&#x27;inertie, gyroscopie, équilibrage</span>
            </div>
            <span class="duration">17 min</span>
          </li>
          <li id="SII_2A_10_energetique" data-src="audio/SII/SII_2A_10_energetique.m4a" data-title="SII 2A (10/12) — Énergétique" tabindex="0" role="button">
            <div>
              <span class="track-title">10. Énergétique</span>
              <span class="track-sub">Puissance, TEC, rendement · Inertie équivalente, choix moteur</span>
            </div>
            <span class="duration">13 min</span>
          </li>
          <li id="SII_2A_11_puissance_RdM" data-src="audio/SII/SII_2A_11_puissance_RdM.m4a" data-title="SII 2A (11/12) — Puissance et RdM" tabindex="0" role="button">
            <div>
              <span class="track-title">11. Puissance et RdM</span>
              <span class="track-sub">Wh, MLI, moteur CC · Irréversibilité, traction, flexion</span>
            </div>
            <span class="duration">25 min</span>
          </li>
          <li id="SII_2A_12_SLCI_performances" data-src="audio/SII/SII_2A_12_SLCI_performances.m4a" data-title="SII 2A (12/12) — SLCI : performances" tabindex="0" role="button">
            <div>
              <span class="track-title">12. SLCI : performances</span>
              <span class="track-sub">Stabilité, précision, P-I-D · Marges, correcteurs, non-linéarités</span>
            </div>
            <span class="duration">12 min</span>
          </li>
        </ul>

        <div class="sub-label">Culture</div>
        <ul class="playlist">
          <li id="SII_culture_torseur" data-src="audio/SII/SII_culture_torseur.m4a" data-title="SII — Culture : Torseur" tabindex="0" role="button">
            <div>
              <span class="track-title">Torseur</span>
              <span class="track-sub">Culture SII</span>
            </div>
            <span class="duration">21 min</span>
          </li>
          <li id="SII_culture_capteurs" data-src="audio/SII/SII_culture_capteurs.m4a" data-title="SII — Culture : Capteurs" tabindex="0" role="button">
            <div>
              <span class="track-title">Capteurs</span>
              <span class="track-sub">Culture SII</span>
            </div>
            <span class="duration">27 min</span>
          </li>
          <li id="SII_culture_conversion_electrique" data-src="audio/SII/SII_culture_conversion_electrique.m4a" data-title="SII — Culture : Conversion électrique" tabindex="0" role="button">
            <div>
              <span class="track-title">Conversion électrique</span>
              <span class="track-sub">Culture SII</span>
            </div>
            <span class="duration">18 min</span>
          </li>
          <li id="SII_culture_ingenieurs" data-src="audio/SII/SII_culture_ingenieurs.m4a" data-title="SII — Culture : Ingénieurs" tabindex="0" role="button">
            <div>
              <span class="track-title">Ingénieurs</span>
              <span class="track-sub">Culture SII</span>
            </div>
            <span class="duration">25 min</span>
          </li>
          <li id="SII_culture_incertitudes_mesure" data-src="audio/SII/SII_culture_incertitudes_mesure.m4a" data-title="SII — Culture : Incertitudes de mesure" tabindex="0" role="button">
            <div>
              <span class="track-title">Incertitudes de mesure</span>
              <span class="track-sub">Culture SII</span>
            </div>
            <span class="duration">M4A</span>
          </li>
        </ul>
      </section>
    </div>

    <div class="secret-footer">
      <button type="button" class="flag-secret" id="secret-flag" data-src="A_bad_idea_Im_about_to_do.m4a" data-title="A bad idea I'm about to do" aria-label="Drapeau britannique" title="Drapeau britannique">
        <svg viewBox="0 0 60 36" aria-hidden="true">
          <rect width="60" height="36" fill="#012169"/>
          <path d="M0 0L60 36M60 0L0 36" stroke="#ffffff" stroke-width="6"/>
          <path d="M0 0L60 36M60 0L0 36" stroke="#c8102e" stroke-width="2.4"/>
          <path d="M30 0V36M0 18H60" stroke="#ffffff" stroke-width="10"/>
          <path d="M30 0V36M0 18H60" stroke="#c8102e" stroke-width="6"/>
        </svg>
      </button>
    </div>
  </div>

  <script>
    const audioPlayer = document.getElementById('audio-player');
    const currentTitle = document.getElementById('current-title');
    const statusMsg = document.getElementById('status-msg');
    const tracks = Array.from(document.querySelectorAll('#columns li[data-src]'));
    const secretFlag = document.getElementById('secret-flag');

    /* Anciens noms de fichiers (avant le rangement dans audio/) : les liens déjà partagés restent valides */
    const ANCIENS = {"Programmation_dynamique": "ITC_2A_1_programmation_dynamique", "Theorie_des_jeux": "ITC_2A_2_theorie_des_jeux", "IA": "ITC_2A_3_IA", "SQL": "ITC_2A_4_SQL", "slci": "SII_presentation_SLCI", "mecanique": "SII_culture_torseur", "1_analyse_systemes": "SII_1A_1_analyse_systemes", "2_outils_geometriques": "SII_1A_2_outils_geometriques", "3_cinematique": "SII_1A_3_cinematique", "4_transmission": "SII_1A_4_transmissions", "5_statique": "SII_1A_5_statique", "6_frottements_hyperstatisme": "SII_1A_6_frottement_hyperstatisme", "7_info_num": "SII_1A_7_information_numerique", "8_SLCI_modeliser": "SII_1A_8_SLCI_modeliser", "9_PFD": "SII_2A_9_dynamique_PFD", "10_energetique": "SII_2A_10_energetique", "11_puissance_RdM": "SII_2A_11_puissance_RdM", "12_SLCI_perf": "SII_2A_12_SLCI_performances", "SII_presentation_mecanique": "SII_culture_torseur"};

    function playSource(src, title, activeElement = null) {
      tracks.forEach(t => t.classList.remove('active'));
      if (secretFlag) secretFlag.classList.remove('active');
      if (activeElement) activeElement.classList.add('active');

      statusMsg.textContent = '';
      currentTitle.textContent = title;
      audioPlayer.src = src;
      audioPlayer.load();

      audioPlayer.play().catch(() => {
        statusMsg.textContent = 'Impossible de lancer la lecture automatiquement.';
      });
    }

    function loadTrack(trackElement, autoPlay = false) {
      tracks.forEach(t => t.classList.remove('active'));
      if (secretFlag) secretFlag.classList.remove('active');
      trackElement.classList.add('active');

      statusMsg.textContent = '';
      currentTitle.textContent = trackElement.dataset.title;
      audioPlayer.src = trackElement.dataset.src;
      audioPlayer.load();

      if (autoPlay) {
        audioPlayer.play().catch(() => {
          statusMsg.textContent = 'Impossible de lancer la lecture automatiquement.';
        });
      }
    }

    function choisir(track) {
      loadTrack(track, true);
      history.replaceState(null, '', '#' + track.id);
    }

    tracks.forEach((track) => {
      track.addEventListener('click', () => choisir(track));
      track.addEventListener('keydown', (ev) => {
        if (ev.key === 'Enter' || ev.key === ' ') { ev.preventDefault(); choisir(track); }
      });
    });

    if (secretFlag) {
      secretFlag.addEventListener('click', () => {
        playSource(
          secretFlag.dataset.src,
          secretFlag.dataset.title,
          secretFlag
        );
      });
    }

    audioPlayer.addEventListener('error', () => {
      statusMsg.textContent = `Fichier introuvable ou illisible : ${audioPlayer.getAttribute('src')}`;
    });

    /* Lien direct vers un épisode : index.html#SII_2A_9_dynamique_PFD (nom du fichier sans extension) */
    function trackFromHash() {
      let id = decodeURIComponent(location.hash.slice(1));
      if (!id) return null;
      id = ANCIENS[id] || id;
      return tracks.find(t => t.id === id) || null;
    }
    const linked = trackFromHash();
    if (linked) {
      loadTrack(linked);
      linked.scrollIntoView({ block: 'center' });
    } else {
      loadTrack(tracks[0]);
    }
    window.addEventListener('hashchange', () => {
      const t = trackFromHash();
      if (t) loadTrack(t);
    });

    /* Thème : noir intense par défaut, mode clair en option (choix mémorisé) */
    const themeBtn = document.getElementById('theme');
    const themeLabel = document.getElementById('theme-label');
    function syncTheme() {
      const light = document.documentElement.getAttribute('data-theme') === 'light';
      const next = light ? 'Mode sombre' : 'Mode clair';
      themeBtn.setAttribute('aria-pressed', light ? 'true' : 'false');
      themeBtn.setAttribute('aria-label', 'Passer en ' + next.toLowerCase());
      themeBtn.title = 'Passer en ' + next.toLowerCase();
      themeLabel.textContent = next;
    }
    themeBtn.addEventListener('click', () => {
      const light = document.documentElement.getAttribute('data-theme') !== 'light';
      if (light) document.documentElement.setAttribute('data-theme', 'light');
      else document.documentElement.removeAttribute('data-theme');
      try { localStorage.setItem('podcasts-theme', light ? 'light' : 'dark'); } catch (e) { /* stockage indisponible */ }
      syncTheme();
    });
    syncTheme();

    /* Enchaînement automatique sur l'épisode suivant */
    audioPlayer.addEventListener('ended', () => {
      const currentIndex = tracks.findIndex(t => t.classList.contains('active'));
      if (currentIndex >= 0 && currentIndex < tracks.length - 1) {
        choisir(tracks[currentIndex + 1]);
      }
    });
  </script>

</body>
</html>
