[![Benjamin Baillet · Data Analyst, Business Intelligence, finance quantitative et actuariat à Bordeaux](assets/bb-bordeaux.png)](https://benjaminblt.github.io/)

<p align="center"><em>Comprendre, modéliser et éclairer la décision.</em></p>

<p align="center">
  <a href="https://benjaminblt.github.io/"><img src="https://img.shields.io/badge/Portfolio-193D31?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/benjamin-baillet/"><img src="https://img.shields.io/badge/LinkedIn-426B55?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:benjaminbaillet@icloud.com"><img src="https://img.shields.io/badge/Contact-766343?style=for-the-badge" alt="Contact"></a>
</p>

<p align="center">
  <a href="#profil">Profil</a> ·
  <a href="#projets">Projets</a> ·
  <a href="#expertise">Expertise</a> ·
  <a href="#expérience">Expérience</a> ·
  <a href="#formation">Formation</a> ·
  <a href="#contact">Contact</a>
</p>

## Profil

Je suis **Benjamin Baillet**, diplômé du Master IREF de l’Université de Bordeaux, parcours **Finance quantitative et actuariat**. Je recherche un **CDI ou un CDD à Bordeaux** en analyse de données, Business Intelligence, Data Engineering ou actuariat.

*Parmi les entreprises qui viennent d’entrer en liquidation judiciaire, lesquelles sont clientes chez nous ?* C’est la question qui a guidé mon stage chez **Orange Pro PME**.

J’ai automatisé en Python la collecte de plus de **17 000 annonces du BODACC**, puis croisé ces données avec les fichiers internes. Ce travail a permis d’identifier **129 entreprises clientes en liquidation** et de prévenir les équipes commerciales.

Ce qui me plaît dans la data, c’est de pouvoir suivre une question de bout en bout, du premier échange avec les utilisateurs jusqu’au moment où ils se servent du résultat.

## Projets

Les titres et les illustrations donnent accès aux dépôts des projets, avec le code, les analyses et les documents disponibles.

### [01 · Banque 360](https://github.com/benjaminblt/Banque360_SQL_PowerBI)

*Projet personnel · SQL Server · Power BI · DAX · Docker*

[![Banque 360 · Tableaux de bord du réseau bancaire](assets/banque360.jpg)](https://github.com/benjaminblt/Banque360_SQL_PowerBI)

J’ai conçu en autonomie un outil de pilotage bancaire à partir de **sept jeux de données fictifs**. On peut suivre l’activité de tout le réseau, puis ouvrir la fiche d’une agence pour examiner ses résultats.

J’ai construit un modèle en étoile dans SQL Server et créé **plus de 45 mesures DAX**. Le rapport comprend cinq pages principales, une page de contrôle et une fiche par agence.

### [02 · Scoring du risque de crédit](https://github.com/benjaminblt/Prediction_Risque_Credit)

*Python · pandas · scikit-learn · XGBoost · SHAP*

[![Scoring crédit · Comparaison des modèles de défaut de paiement](assets/scoring.jpg)](https://github.com/benjaminblt/Prediction_Risque_Credit)

Sur **252 131 profils clients**, nous avons comparé plusieurs modèles de prédiction du défaut de paiement et construit une grille de score à partir d’une régression logistique.

XGBoost obtient la meilleure AUC, à **0,7088**. En le réentraînant avec seulement **quatre variables**, nous obtenons une AUC de **0,7086**, presque identique à celle du modèle complet.

### [03 · Immobilier et risques climatiques](https://github.com/benjaminblt/Data_Challenge_Caisse_des_Depots)

*Data Challenge de la Caisse des Dépôts · Python · GeoPandas · QGIS · K-Means*

[![Exposition de 99 actifs immobiliers aux quatre aléas climatiques](assets/data_challenge.jpg)](https://github.com/benjaminblt/Data_Challenge_Caisse_des_Depots)

Nous avons cartographié l’exposition de **99 actifs immobiliers** aux inondations, à la sécheresse, aux feux de forêt et aux vagues de chaleur.

Les inondations représentent le risque moyen le plus élevé du portefeuille. Les cartes font aussi ressortir des zones où le risque de feux de forêt se concentre, un phénomène moins visible dans la moyenne générale.

### [04 · Risque de marché sur Schneider Electric](https://github.com/benjaminblt/Rendements_et_Value_At_Risk)

*R · Séries temporelles · ARMA-APARCH · Value at Risk · Backtesting*

[![Schneider Electric · Volatilité et contrôle des prévisions de pertes](assets/var.jpg)](https://github.com/benjaminblt/Rendements_et_Value_At_Risk)

J’ai comparé quatre méthodes d’estimation de la Value at Risk à partir des rendements de l’action Schneider Electric.

Avec le modèle ARMA-APARCH, les pertes dépassent le seuil prévu **62 fois, pour 62,5 dépassements attendus**. J’ai utilisé les tests de Kupiec et de Christoffersen pour examiner leur fréquence et leur indépendance dans le temps.

### [05 · Prévoir les sorties d’un portefeuille d’entreprises](https://github.com/benjaminblt/Prediction_Sortie_Entreprise)

*Python · Régression logistique · Arbre de décision · k-NN*

[![Sorties d’entreprises · Comparaison des modèles de classification](assets/sortie_entreprises.jpg)](https://github.com/benjaminblt/Prediction_Sortie_Entreprise)

Sur **1 935 entreprises**, seules **135** sont sorties du portefeuille. Nous avons comparé trois modèles à partir de leurs données comptables.

Le modèle k-NN obtient la meilleure AUC (**0,7325**), mais détecte encore peu de sorties. C’est la principale limite de l’étude pour une équipe qui voudrait utiliser ces prévisions comme système d’alerte.

### [06 · Optimisation des échanges de reins](https://github.com/benjaminblt/Probleme_Echange_De_Reins)

*Python · Théorie des graphes · PuLP · CBC · Optimisation combinatoire*

[![Échanges de reins · Compatibilités et sélection des cycles de dons](assets/reins.jpg)](https://github.com/benjaminblt/Probleme_Echange_De_Reins)

Quand un don direct est impossible, plusieurs couples donneur-patient peuvent parfois former un cycle de dons compatibles.

Nous avons représenté les compatibilités par un graphe, puis recherché les combinaisons permettant le plus grand nombre de greffes. La contrainte centrale est qu’un même couple ne peut participer qu’à un seul cycle.

### [07 · Modélisation actuarielle du coût des sinistres](https://github.com/benjaminblt/Modelisation_Actuarielle_Cout_Sinistres)

*R · Modèle collectif de risque · Monte-Carlo · Panjer · Convolution*

[![Charge totale des sinistres · Comparaison des trois méthodes actuarielles](assets/sinistres.png)](https://github.com/benjaminblt/Modelisation_Actuarielle_Cout_Sinistres)

Nous avons modélisé séparément le nombre de sinistres et leur coût individuel pour estimer la distribution des pertes annuelles d’un portefeuille.

Nous avons ensuite comparé la simulation de Monte-Carlo, la récursion de Panjer et la convolution. Les trois distributions sont très proches. Par exemple, la charge moyenne simulée atteint **995,76 unités monétaires** pour une valeur théorique de **1 000**.

### [08 · Prévision de la production pétrolière en Thaïlande](https://github.com/benjaminblt/Prevision_Production_Petrole)

*R · Économétrie · Séries temporelles · ARIMA*

[![Production pétrolière en Thaïlande · Historique et prévisions](assets/petrole.png)](https://github.com/benjaminblt/Prevision_Production_Petrole)

J’ai étudié la production annuelle de 1971 à 2021 et comparé **18 modèles ARIMA** pour établir des prévisions jusqu’en 2025.

Une année de données supplémentaire a suffi à changer le modèle retenu. Selon le critère BIC, le meilleur modèle était un ARIMA(3,1,2) sur la série initiale, puis un ARIMA(3,1,0) après l’ajout de la production de 2022.

### [09 · Analyse financière et valorisation de Bonduelle](https://github.com/benjaminblt/Analyse_Financiere_Valorisation_Bonduelle)

*Excel · Analyse financière · Trésorerie · Valorisation*

[![Bonduelle · Rentabilité, solvabilité et trésorerie de 2021 à 2023](assets/bonduelle.png)](https://github.com/benjaminblt/Analyse_Financiere_Valorisation_Bonduelle)

Nous avons étudié les comptes de Bonduelle de **2021 à 2023**. Malgré une trésorerie nette positive, la rentabilité et la capacité du groupe à générer de la trésorerie se sont dégradées sur la période.

Nous avons également testé les modèles de Gordon-Shapiro et de Feltham-Ohlson. Pour ce dernier, les coefficients estimés ne remplissaient pas les conditions théoriques du modèle.

### [10 · Stratégies d’investissement sur l’Euro Stoxx 50](https://github.com/benjaminblt/Strategies_Quantitatives_Investissements)

*Python · pandas · Gestion de portefeuille · Markowitz · Backtesting*

[![Euro Stoxx 50 · Comparaison des stratégies d’investissement](assets/eurostoxx.png)](https://github.com/benjaminblt/Strategies_Quantitatives_Investissements)

Sur **44 actions**, nous avons comparé une stratégie de suivi de tendance à une allocation de Markowitz, qui tient compte du risque et des corrélations entre les titres.

Nous avons confronté leurs performances à celles de l’indice entre 2019 et 2023. Pour évaluer leur intérêt en conditions réelles, il resterait à intégrer les frais de transaction et à tester les stratégies sur une période distincte.

## Expertise

- **Analyse de données et machine learning** · Python, R, pandas, scikit-learn, C++. Préparation des données, classification, segmentation et séries temporelles.
- **Business Intelligence** · Power BI, Power Query, DAX, Excel et QlikView. Indicateurs de performance, tableaux de bord et reporting automatisé.
- **Data Engineering** · SQL Server, Docker, Git et GitHub. Collecte, transformation, contrôles qualité, modélisation en étoile et documentation.
- **Finance quantitative et actuariat** · Modélisation des sinistres, tarification, simulation, mesure des risques et validation de modèles.

## Expérience

### Orange Pro PME · Data Analyst

*Bordeaux · Stage de six mois · 2025*

J’ai mené en autonomie le projet de veille économique, du recueil du besoin à la mise en place des alertes. Les équipes ont ainsi pu repérer certaines situations à risque **jusqu’à deux mois plus tôt**.

J’ai également automatisé des traitements hebdomadaires et mensuels sous Excel, réalisé **10 cartographies interactives** et documenté les procédures pour les équipes utilisatrices.

### Professeur particulier de mathématiques

*Près de cinq ans, en parallèle de mes études*

Quand un élève bloquait, je lui demandais de me montrer la dernière étape qu’il avait comprise. J’ai gardé ce réflexe quand je présente un modèle ou un tableau de bord. Pour expliquer un résultat, je pars de ce que mon interlocuteur connaît déjà.

## Formation

**Université de Bordeaux**

- **Master Ingénierie des risques économiques et financiers (IREF)** · Parcours Finance quantitative et actuariat · 2025
- **Licence en ingénierie mathématique** · Mention Bien

**Lycée Montaigne · Bordeaux**

- **Classe préparatoire MPSI** · Une année en mathématiques, physique et sciences de l’ingénieur

**Certification AMF** · Autorité des marchés financiers

## Une année à l’international

Après mon master, j’ai travaillé **88 jours dans le secteur agricole en Australie**. J’ai poursuivi mon voyage en Nouvelle-Zélande et en Asie, notamment au Japon, au Vietnam et en Indonésie.

Entre le travail et le bénévolat, j’ai pris l’habitude de communiquer en anglais au quotidien et de trouver ma place dans de nouvelles équipes.

**Anglais · TOEIC 830/990**, obtenu avant mon départ.

## Contact

Je souhaite rejoindre une équipe à **Bordeaux** où je pourrai travailler sur la qualité des données, l’automatisation ou la modélisation des risques. Les applications en banque et en assurance m’intéressent particulièrement.

<p align="center">
  <strong>Benjamin Baillet</strong><br>
  <a href="https://benjaminblt.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/benjamin-baillet/">LinkedIn</a> ·
  <a href="mailto:benjaminbaillet@icloud.com">benjaminbaillet@icloud.com</a>
</p>
