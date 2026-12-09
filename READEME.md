# AtlasDistrib — Analyse de la Performance Commerciale (2024–2025)

## Aperçu du projet
Ce projet Power BI analyse la performance commerciale, la rentabilité des produits, la répartition géographique et client ainsi que l'atteinte des objectifs sur la période **2024–2025** pour **AtlasDistrib**. L'objectif est de fournir un tableau de bord clair, interactif et orienté prise de décision.

## Structure du rapport
* **Synthèse** : vue d'ensemble des indicateurs clés (`CA HT`, marge, quantités et tendances générales) pour cadrer rapidement l'activité.
* **Produits** : analyse du catalogue avec mise en avant du **Top 10 produits** par `CA HT` et identification des sous-catégories sous le seuil de marge de `15 %` via une ligne de référence constante.
* **Clients et territoires** : lecture géographique et segmentée par ville, zone commerciale, type de client et canal de vente, accompagnée d'un tableau de suivi des clients et de l'évolution du CA.
* **Performance commerciale 2025** : pilotage de l'exercice **2025** incluant une jauge annuelle, l'évolution mensuelle (`CA HT` vs `Objectif CA`), un tableau par commercial et une comparaison du taux de réalisation par zone commerciale face au seuil des `100 %`.
* **Fiche produit** : vue détaillée par produit (exemple : *Apple iPhone 15*), accessible via *drillthrough* avec bouton de retour, présentant les KPIs clés, la comparaison mensuelle (`CA HT` vs `CA N-1`) ainsi que la répartition par canal et par zone commerciale.

## Nettoyage, contraintes techniques et choix de conception
* **Suppression des valeurs `(Blank)`** : filtrage des valeurs vides parasites au niveau des visuels (notamment sur `Zone commerciale`) pour garantir une lecture propre et fiable.
* **Adaptation cartographique (contrainte Azure Maps)** : en raison d'une restriction liée aux paramètres administrateur du *tenant*, l'affichage territorial/géographique a été adapté vers une carte fonctionnelle ou un graphique en barres horizontales (`CA HT par ville`) selon la lisibilité recherchée.
* **Navigation par drillthrough** : l'onglet **Fiche produit** est masqué de la barre de navigation principale afin d'alléger l'interface tout en restant accessible en contexte depuis les analyses produits.
* **Qualité d'affichage** : vérification des filtres (`2025`, sélection globale des zones lorsque pertinent) et capture des vues sans barres d'outils sélectionnées.
  
## Questions analytiques et réponses

- **Q1. Quel est le chiffre d'affaires HT 2025 et comment a-t-il évolué par rapport à 2024 ?**
  - **Réponse :** Le CA HT 2025 s'élève à **81 250 070 MAD** (hors comptes internes), en hausse de **+12,3 %** par rapport à 2024. *(À vérifier et compléter selon l'affichage exact de la page Synthèse).*

- **Q2. Quelle catégorie de produits pèse le plus dans le CA, et laquelle dégage le meilleur taux de marge ?**
  - **Réponse :** Identifier la catégorie dominante en CA HT via le graphique *CA HT par catégorie* (page *Synthèse*) et comparer avec le *Taux de marge* par catégorie/sous-catégorie (page *Produits*) pour repérer la plus rentable en pourcentage. *(Compléter avec le nom exact de la catégorie et le % lu sur le rapport).*

- **Q3. Quel canal de vente progresse le plus entre 2024 et 2025 ?**
  - **Réponse :** Comparer les résultats de 2024 et 2025 sur les canaux (*Magasin*, *Site Web*, *Grands Comptes*) à l'aide du segment *Année* et des visuels par canal. *(Compléter avec le canal en tête et son évolution/part).*

- **Q4. Quelles régions progressent et lesquelles reculent ?**
  - **Réponse :** Sur la page *Clients et territoires*, utiliser l'exploration *Zone commerciale > Région > Ville* et comparer *CA HT* vs *CA N-1*. À titre de repère, la *Zone Centre* représente environ **41 %** du CA en 2025 et une seule région recule par rapport à 2024. *(Lister les régions concernées selon le rapport).*

- **Q5. Quels commerciaux n'ont pas atteint leur objectif 2025, et de combien ?**
  - **Réponse :** Sur la page *Performance commerciale 2025* (filtrée sur 2025), consulter le tableau des commerciaux (*Objectif CA*, *Taux de réalisation* et *Écart à l'objectif*). Le taux de réalisation global est de **98,9 %** avec **5 commerciaux sur 10** sous leur objectif. *(Lister les noms et l'écart en MAD de chacun).*

- **Q6. Quel est le mois record de 2025 ? Comment se répartit le CA dans l'année ?**
  - **Réponse :** Repérer le pic mensuel et la répartition sur les 12 mois de 2025 via la courbe mensuelle (*Synthèse*) ou l'histogramme/courbe mensuel (*Performance commerciale 2025*). *(Préciser le mois record et la tendance saisonnière observée).*

- **Q7. Quels sont les 3 produits les plus vendus en CA en 2025, et que remarquez-vous sur leur marge ?**
  - **Réponse :** Consulter le *Top 10 produits* et la matrice / *Fiche produit* (page *Produits* et *Fiche produit*, année 2025) pour identifier les 3 premiers en CA HT et analyser le niveau de leur marge brute et taux de marge. *(Préciser les 3 produits et l'observation sur leur marge).*

## Limite méthodologique

- L'application du coût unitaire standard du catalogue 2025 aux ventes de 2024 constitue une simplification qui **sous-estime la marge de 2024**.
```[cite: 11, 12, 25, 26, 27, 28, 29]

Ghir copi had l-bloc, bddel les points li bin 9wass b-l-ar9am o s-smayat li ghat-9ra mn dashboard dyalk, o dir commit f `README.md`. Mli tkon wajd l-fichier dyal **Android Apps Dashboard**, sifto o n-bdawh!
## Organisation du dépôt
* `AtlasDistrib_<NomPrenom>.pbix` : rapport Power BI interactif complet.
* `captures/` : captures d'écran des différentes pages du rapport.
* `fichier_reponse/` : synthèse structurée et réponses du projet.
* `README.md` : présentation générale du projet et des choix réalisés.
