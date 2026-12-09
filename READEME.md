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

## Organisation du dépôt
* `AtlasDistrib_<NomPrenom>.pbix` : rapport Power BI interactif complet.
* `captures/` : captures d'écran des différentes pages du rapport.
* `fichier_reponse/` : synthèse structurée et réponses du projet.
* `README.md` : présentation générale du projet et des choix réalisés.