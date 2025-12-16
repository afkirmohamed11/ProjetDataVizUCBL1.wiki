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
1.  **[Scaphandre (Hubblo)](https://hubblo.org/fr/realisations/) :** Agent de métrologie. *Notre apport :* Focus sur la visualisation pédagogique/exploratoire plutôt que la collecte technique.
2.  **[Datavizta (Boavizta)](https://datavizta.boavizta.org/) :** Référence méthodologique. *Notre apport :* Ajout de la dimension temporelle et dynamique.
3.  **Littérature PUE :** Pour contextualiser l'efficacité énergétique.

## Organisation
* **Communication :** WhatsApp/Discord + GitHub Issues/PR.
* **Sessions de travail :** Hebdomadaire le samedi + travail asynchrone.

**Rôles identifiés :(non confirmé !)**
* *Data Wrangling / Pré-traitement :* Lokmane AKKOUH
* *Développement D3.js :* Toute l'équipe
* *Design:* Hamza MOTASSIM & Mohamed Rida BEN TOUHAMI
* *Suivi projet :* Mohamed AFKIR