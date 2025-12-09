# Description du Projet - Visualisation Impact Data Centers

## Quel est le problème abordé / à quel besoin répondez vous ?
L'impact environnemental du numérique, et spécifiquement des centres de données (data centers), est une préoccupation majeure mais souvent invisible (« le cloud »). Le problème abordé est la difficulté pour les gestionnaires d'infrastructures ou le public de visualiser concrètement la consommation énergétique et l'empreinte carbone associée au matériel serveur. 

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

* **Boavizta (Datavizta) :** Données sous-jacentes au matériel (calcul impact CO2 fabrication/usage).
    * *Limite :* Facteurs d'impacts moyens/théoriques.
* **Hubblo / Scaphandre :** Données d'analyse de consommation énergétique en France.
    * *Intérêt :* Données réelles.
* **IEEE Dataport (Backup) :** Dataset de consommation énergétique d'un serveur.

**[Plan de secours](https://ieee-dataport.org/open-access/data-server-energy-consumption-dataset) :** Si les données du data-center de Lyon 1 ou de Hubblo ne sont pas disponibles, nous utiliserons le jeu de données IEEE (serveur au Portugal) pour la partie électrique, couplé aux données Boavizta.

## Travaux importants liés au projet
1.  **[Scaphandre (Hubblo)](https://hubblo.org/fr/realisations/) :** Agent de métrologie. *Notre apport :* Focus sur la visualisation pédagogique/exploratoire plutôt que la collecte technique.
2.  **[Datavizta (Boavizta)](https://datavizta.boavizta.org/) : ** Référence méthodologique. *Notre apport :* Ajout de la dimension temporelle et dynamique.
3.  **Littérature PUE :** Pour contextualiser l'efficacité énergétique.

## Organisation
* **Communication :** WhatsApp/Discord + GitHub Issues/PL.
* **Sessions de travail :** Hebdomadaire le samedi + travail asynchrone.

**Rôles identifiés :(non confirmé !)**
* *Data Wrangling / Pré-traitement :* Lokmane AKKOUH
* *Développement D3.js :* Toute l'équipe
* *Design:* Hamza MOTASSIM & Mohamed Rida BEN TOUHAMI
* *Suivi projet :* Mohamed AFKIR