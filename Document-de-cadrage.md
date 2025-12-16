# Description du Projet - Visualisation Impact Data Centers

## Quel est le problème abordé / à quel besoin répondez vous ? 

L’impact environnemental du numérique, et plus particulièrement des centres de données (*data centers*), constitue une préoccupation majeure mais demeure souvent abstrait et peu visible pour le grand public (« le cloud »). Le problème abordé réside dans la difficulté, pour les gestionnaires d’infrastructures comme pour les utilisateurs, de visualiser concrètement la consommation énergétique liée au matériel serveur.

À ce stade du projet, nous disposons principalement de données de **consommation énergétique**, tandis que les données précises relatives à l’**empreinte carbone** ne sont pas encore disponibles. Nous prévoyons toutefois d’explorer les possibilités offertes par la plateforme **Datavizta (Boavizta)** afin d’intégrer, si elles sont accessibles, des estimations de l’impact carbone associées aux différents composants et types de matériel.

L’objectif est ainsi de rendre ces informations tangibles et explorables, en établissant un lien clair entre le matériel physique, son usage et, à terme, son coût environnemental en termes d’énergie et d’émissions de CO₂.


Nous répondons au besoin de rendre ces données tangibles et explorables afin de mieux comprendre le lien entre le matériel physique, son usage et son coût écologique (CO2/énergie).

## Public et Tâches
**Public principal :** Administrateurs systèmes, décideurs IT (DSI), étudiants et chercheurs.

**3 Tâches principales :**
1. **Comparer l'impact carbone du matériel :** Identifier quels composants ou types de serveurs ont l'empreinte de fabrication et d'usage la plus élevée (via les données Boavizta).
2. **Visualiser la consommation dans le temps :** Observer les pics de consommation énergétique d'un serveur et les corréler avec son activité (via les données IEEE ou Hubblo).
3. **Simuler des scénarios d'équipement :** Estimer l'impact total d'un data center en fonction d'hypothèses sur son équipement (nombre de serveurs, type de matériel).

*Pourquoi ces tâches ?* Elles permettent de passer de la simple constatation théorique à l'action concrète (choix de matériel ou optimisation).

## Sources de données choisies
Nous comptons fusionner des données de spécifications (théoriques) et des données de consommation (réelles).

* **[Datavizta (Boavizta)](https://datavizta.boavizta.org/) :** Données sous-jacentes au matériel (calcul impact CO2 fabrication/usage).
    * *Situation :* Les données utilisées proviennent du site **Datavizta** ; elles ont été téléchargées, structurées et stockées localement dans le dépôt GitHub du projet :  https://github.com/afkirmohamed11/ProjetDataVizUCBL1/tree/main/data
* **[Scaphandre (Hubblo)](https://hubblo.org/fr/realisations/) :** Données d'analyse de consommation énergétique en France.
    * *Intérêt :* Données réelles.
    * *Situation :* Accès aux données en attente ; notre encadrant a pris contact avec l’équipe Hubblo et nous attendons leur réponse pour pouvoir exploiter ces données dans le cadre du projet.
* **[IEEE Dataport (Backup)](https://ieee-dataport.org/open-access/data-server-energy-consumption-dataset) :** Dataset de consommation énergétique d'un serveur au Portugal.



## Travaux importants liés au projet
### 1. [Scaphandre (Hubblo)](https://github.com/hubblo-org/scaphandre)
* **Ce qu'il fait :** Agent de métrologie capable de remonter la consommation électrique au niveau des processus.
* **Limite :** Outil backend technique fournissant des données brutes (Watts) sans contexte écologique, destiné aux administrateurs systèmes.
* **Notre apport :** Focus sur la visualisation pédagogique et l'exploration pour les décideurs, transformant la donnée brute en métrique écologique.

### 2. [Datavizta (Boavizta)](https://datavizta.boavizta.org/)
* **Ce qu'il fait :** Base de référence méthodologique pour l'impact CO2 de la fabrication et de l'usage.
* **Limite :** Approche statique basée sur des inventaires.
* **Notre apport :** Utilisation de ces données comme socle, en y ajoutant la dimension temporelle et dynamique de la consommation réelle.

### 3. [Cloud Carbon Footprint](https://www.cloudcarbonfootprint.org/)
* **Ce qu'il fait :** Dashboard estimant les émissions carbone des grands fournisseurs cloud (AWS, Azure, GCP).
* **Limite :** Basé sur des estimations issues de la facturation (reporting mensuel) et non sur la mesure physique directe.
* **Notre apport :** Visualisation en temps réel (« Live ») pour observer l'impact immédiat d'une tâche informatique.

### 4. [Netdata](https://www.netdata.cloud/)
* **Ce qu'il fait :** Standard industriel du monitoring d'infrastructure temps réel, très fluide.
* **Limite :** Surcharge d'information (*Information Overload*) et complexité élevée pour un non-expert.
* **Notre apport :** Une interface « Zen » et épurée, reprenant la fluidité de Netdata mais focalisée uniquement sur les métriques d'efficacité énergétique (PUE, CO2).

### 5. [Electricity Maps](https://app.electricitymaps.com/)
* **Ce qu'il fait :** Carte en direct de l'intensité carbone ($gCO_2/kWh$) des réseaux électriques nationaux.
* **Limite :** Vue externe uniquement (réseau), sans lien avec la consommation interne du Data Center.
* **Notre apport :** Intégration de cette donnée pour calculer l'empreinte réelle : croisement de la consommation interne (Scaphandre) avec l'intensité du réseau (Electricity Maps).

### 6. Données Banque Mondiale (World Bank)
* **Ce qu'il fait :** Données historiques de consommation électrique par habitant.
* **Notre apport :** **Contextualisation et Benchmarking.** Utiliser ces moyennes pour rendre les chiffres parlants (ex : « Ce serveur consomme autant que 3 foyers français »).

### 7. Littérature PUE (Power Usage Effectiveness)
* **Usage :** Indicateur standard de l'industrie pour contextualiser l'efficacité énergétique des infrastructures (ratio énergie totale / énergie équipement IT).

## Organisation
* **Communication :** WhatsApp/Discord + GitHub Issues/PR.
* **Sessions de travail :** Hebdomadaire le samedi + travail asynchrone.

**Rôles identifiés :(non confirmé !)**
* *Data Wrangling / Pré-traitement :* Lokmane AKKOUH
* *Développement D3.js :* Toute l'équipe
* *Design:* Hamza MOTASSIM & Mohamed Rida BEN TOUHAMI
* *Suivi projet :* Mohamed AFKIR