# Description du Projet - Visualisation Impact Data Centers

## Quel est le problème abordé / à quel besoin répondez vous ? 

L'impact environnemental du numérique, et plus particulièrement des centres de données (*data centers*), constitue une préoccupation majeure mais demeure souvent abstrait et peu visible pour le grand public (« le cloud »). Le problème abordé réside dans la difficulté, pour les gestionnaires d'infrastructures comme pour les utilisateurs, de visualiser concrètement la consommation énergétique liée au matériel serveur.

Notre projet combine des **données de consommation énergétique réelles** (UCBL1, Portugal) avec des **données d'efficacité énergétique** (PUE, SpecPower) et des **données d'impact carbone** (Climatiq, Google CFE). L'objectif est de rendre ces informations tangibles et explorables, en établissant un lien clair entre le matériel physique, son usage et son coût environnemental en termes d'énergie et d'émissions de CO₂.

## Public et Tâches
**Public principal :** Administrateurs systèmes, décideurs IT (DSI), étudiants et chercheurs.

**3 Tâches principales :**
1. **Comparer l'efficacité énergétique du matériel :** Identifier quels serveurs et composants offrent les meilleurs ratios performance/consommation (via les benchmarks SpecPower et TechPowerUp).
2. **Visualiser la consommation dans le temps :** Observer les pics de consommation énergétique et les corréler avec l'activité (via les données UCBL1 et Portugal).
3. **Contextualiser l'impact régional :** Comprendre comment l'intensité carbone varie selon les régions cloud (via les données Google CFE et Climatiq).

*Pourquoi ces tâches ?* Elles permettent de passer de la simple constatation théorique à l'action concrète (choix de matériel, localisation des charges de travail, optimisation).

## Sources de données utilisées

Nous fusionnons des données de spécifications (théoriques), des données de consommation (réelles), et des données d'impact environnemental.

### Données de consommation réelle

* **[UCBL1 - Centre de Données Universitaire](data/ucbl1/)** 
    * *Contenu :* Relevés mensuels des compteurs électriques du data center de l'Université Claude Bernard Lyon 1.
    * *Fichiers :* Consommation par compteur, profils de charge, saisonnalité, heatmaps, analyses Pareto.
    * *Période :* Février - Octobre (données cumulées mensuelles).

* **[IEEE Dataport - Serveur Portugal](data/portugal/)**
    * *Contenu :* Dataset de consommation énergétique d'un serveur au Portugal.
    * *Fichiers :* Données quotidiennes, patterns horaires, patterns par jour de semaine, heatmaps.
    * *Source originale :* [IEEE Dataport - Server Energy Consumption Dataset](https://ieee-dataport.org/open-access/data-server-energy-consumption-dataset)

### Données d'efficacité énergétique (PUE)

* **[Google Data Centers PUE](data/google/)**
    * *Contenu :* Historique du PUE (Power Usage Effectiveness) des data centers Google de 2011 à 2025.
    * *Granularité :* Trimestrielle, par site géographique.
    * *Sites couverts :* 15+ sites mondiaux (Finlande, Belgique, Singapour, Oregon, Iowa, etc.).

* **[Uptime Institute Global Average](data/uptime-%20global%20average/)**
    * *Contenu :* Moyenne mondiale historique du PUE des data centers (2007-2025).
    * *Usage :* Benchmark de l'industrie pour contextualiser l'efficacité.

* **[Climatiq - Cloud Providers](data/climatiq/)**
    * *Contenu :* PUE des grands fournisseurs cloud (AWS, GCP, Azure) et émissions CO₂ par région.
    * *Fichiers :* Émissions AWS/Azure/GCP par région, PUE par provider.

### Données d'intensité carbone

* **[Google Carbon Free Energy (CFE)](data/yearly%20Carbon%20free%20energy%20for%20Google%20Cloud%20regions/)**
    * *Contenu :* Pourcentage d'énergie décarbonée et intensité carbone du réseau électrique par région Google Cloud.
    * *Période :* 2019-2024 (fichiers annuels).
    * *Régions :* 45+ régions cloud mondiales.

### Données de benchmarking matériel

* **[SPEC Power Servers (SpecPower ssj2008)](data/EfficiencyAnalysis%20-%20SpecPower%20Servers.csv)**
    * *Contenu :* 1000+ benchmarks d'efficacité énergétique de serveurs (performance/watt à différents niveaux de charge).
    * *Informations :* Vendor, modèle, processeur, RAM, consommation par niveau de charge (10%-100%), année.
    * *Usage :* Comparaison d'efficacité entre générations de serveurs.

* **[TechPowerUp SSDs](data/EfficiencyAnalysis%20-%20TechPowerUp%20SSDs.csv)**
    * *Contenu :* Données d'efficacité énergétique des disques SSD.
    * *Usage :* Analyse de l'impact des composants de stockage.

* **[CPU/GPU Data (Terminals)](data/terminals/)**
    * *Contenu :* Données enrichies de consommation CPU et comparaison CPU/GPU.
    * *Format :* JSON

### Données macro et contexte global

* **[IEA - International Energy Agency](data/iae/)**
    * *Contenu :* Tendances mondiales de la consommation électrique numérique, part des data centers et réseaux dans la demande globale.
    * *Chiffres clés :* Data centers = 240-340 TWh (2022), 1-1.3% de la demande électrique mondiale.

* **[California Data Centers](data/californie/)**
    * *Contenu :* Projections d'impact des data centers en Californie (émissions CO₂, consommation électrique, eau, coûts sanitaires).
    * *Période :* 2019-2028 (incluant projections haute/basse).

## Travaux importants liés au projet

### 1. [Scaphandre (Hubblo)](https://github.com/hubblo-org/scaphandre)
* **Ce qu'il fait :** Agent de métrologie capable de remonter la consommation électrique au niveau des processus.
* **Limite :** Outil backend technique fournissant des données brutes (Watts) sans contexte écologique.
* **Notre apport :** Focus sur la visualisation pédagogique et l'exploration pour les décideurs.

### 2. [Datavizta (Boavizta)](https://datavizta.boavizta.org/)
* **Ce qu'il fait :** Base de référence méthodologique pour l'impact CO₂ de la fabrication et de l'usage.
* **Limite :** Approche statique basée sur des inventaires.
* **Notre apport :** Ajout de la dimension temporelle et dynamique via nos données de consommation réelle.

### 3. [Cloud Carbon Footprint](https://www.cloudcarbonfootprint.org/)
* **Ce qu'il fait :** Dashboard estimant les émissions carbone des fournisseurs cloud (AWS, Azure, GCP).
* **Limite :** Basé sur des estimations issues de la facturation (reporting mensuel).
* **Notre apport :** Visualisation comparative des régions via données CFE réelles.

### 4. [Netdata](https://www.netdata.cloud/)
* **Ce qu'il fait :** Standard industriel du monitoring d'infrastructure temps réel.
* **Limite :** Surcharge d'information (*Information Overload*) et complexité élevée.
* **Notre apport :** Interface épurée focalisée uniquement sur les métriques d'efficacité énergétique (PUE, CO₂).

### 5. [Electricity Maps](https://app.electricitymaps.com/)
* **Ce qu'il fait :** Carte en direct de l'intensité carbone (gCO₂/kWh) des réseaux électriques nationaux.
* **Limite :** Vue externe uniquement (réseau), sans lien avec la consommation interne.
* **Notre apport :** Intégration des données CFE Google pour contextualiser l'impact des régions cloud.

### 6. Littérature PUE (Power Usage Effectiveness)
* **Usage :** Indicateur standard de l'industrie (ratio énergie totale / énergie équipement IT).
* **Notre apport :** Visualisation de l'évolution historique du PUE global (Uptime Institute) et par site (Google).

## Organisation du Projet

* **Communication :** WhatsApp/Discord + GitHub Issues/PR.
* **Sessions de travail :** Hebdomadaire le samedi + travail asynchrone.

**Rôles identifiés :**
* *Data Wrangling / Pré-traitement :* Lokmane AKKOUH
* *Développement D3.js :* Toute l'équipe
* *Design :* Hamza MOTASSIM & Mohamed Rida BEN TOUHAMI
* *Suivi projet :* Mohamed AFKIR & Lokmane AKKOUH



## Credits

This project uses a template provided by [themewagon](https://themewagon.com/themes/milky/). We acknowledge and thank them for their work.
