# Peer-review projet Dataviz Lyon1 M2 2025-2026

**Date :** 15 Décembre 2025  
**Groupe auteur de la relecture :** 5  
**Groupe sur lequel porte la relecture :** Imane Gara, Olivia Chen - Groupe 10

---

## Problème

### Reformuler le problème tel que vous l'avez compris (2/3 phrases maximum)

Le projet vise à sensibiliser le public, notamment les grands consommateurs, à l'impact environnemental et social de la fast fashion, caractérisée par un renouvellement ultra-rapide des collections. Les impacts négatifs incluent les émissions de CO₂, la pollution (air, eau, sols) et des conditions de travail non conformes. L'objectif est de visualiser ces chiffres pour permettre aux consommateurs de juger leurs actions de manière plus concrète qu'avec de simples données brutes.

### Clarifier si le problème vous semble valide

**Si oui** : proposer une direction en particulier qui vous semble intéressante à creuser  
**Si non** : proposer une alternative réaliste (même données / même contexte global)

Le problème est très valide et actuel. La direction la plus prometteuse réside dans l'articulation entre la Tâche 1 et la Tâche 3. Il serait pertinent de creuser la modélisation de la relation entre la fréquence d'achat des "consommateurs générés" et le taux de carbone réel par achat. Une visualisation qui montre l'impact cumulé d'un consommateur moyen (représenté par le graphique "nb achat vs nom") serait très engageante.

**Attention critique :** La génération de données synthétiques pose un risque majeur de biais. Si vous inventez des corrélations (par exemple entre richesse et fréquence d'achat), votre visualisation montrera ce que vous pensez être la réalité plutôt que la réalité elle-même. Il vaut mieux un petit jeu de données réel et honnête qu'un gros jeu de données fictif.

---

## État de l'art

### Proposer deux références (projet, site, article scientifique) complétant celles citées

Soyez précis et expliquer pourquoi elle vous semble intéressante pour le groupe.

#### Référence 1

**Référence :** Un outil interactif de "Calculateur d'empreinte carbone mode" (par exemple, celui d'une ONG environnementale).

**Intérêt :** Cela pourrait servir de modèle pour la Tâche 3 en fournissant une structure pour la détermination et la visualisation du taux de carbone par achat. Cela guiderait la conception de l'interaction (via un clic sur le "consommateur fictif") pour estimer l'impact annuel.

#### Référence 2

**Référence :** Une étude de cas de visualisation utilisant des graphiques en étoile (Radar Chart) pour comparer des critères non financiers (qualité, éthique, impact CO₂) entre plusieurs marques concurrentes.

**Intérêt :** Les auteurs ont déjà envisagé un "Graphe en étoile/pays". Cette référence fournirait des bonnes pratiques de design pour s'assurer que les axes (déchet, eau, production, CO₂) restent lisibles et ne souffrent pas de l'encombrement observé dans l'une des références citées.

---

## Proposition

### Expliquer ce que vous aimez (3 phrases)

1. L'idée de la visualisation en "fleur" est très originale et s'inspire intelligemment d'un rapport de bonheur pour permettre une comparaison aisée des impacts par pays.

2. La méthode d'étude de la corrélation consommateur/achat via des données générées est un moyen pragmatique d'élargir la base pour la sensibilisation, tant que la transparence est assurée.

3. Le plan d'organisation est très structuré, avec des rôles clairs (Imane pour le design/D3, Olivia pour le pré-traitement/GitHub) et une gestion efficace via Discord et GitHub.

### Expliquer ce que vous auriez fait différemment (3 suggestions)

1. **Justifier la génération de données (Tâche 1) :** Pour la crédibilité, assurer que les hypothèses utilisées pour générer les données (consommateurs fictifs) soient explicitement ancrées dans des statistiques réelles (même macro) avant de chercher la corrélation financière/fréquence d'achat. Attention au préjugé : la Fast Fashion étant définie par ses prix bas, il est possible que les "grands consommateurs" soient des personnes à revenus modestes, contrairement à l'intuition. Assurez-vous que votre visualisation permette de voir les surprises et pas seulement de confirmer des hypothèses.

2. **Harmoniser les sources et gérer l'incohérence géographique :** Le jeu de données Kaggle est limité à 5 marques et 10 pays spécifiques (Indonésie, Vietnam, USA, etc.). Si vos consommateurs (vos connaissances) sont en France, leurs données ne correspondront pas géographiquement aux données de production du dataset Kaggle. Je suggérerais de limiter toutes les visualisations aux pays et marques disponibles pour une cohérence maximale, et de clarifier comment vous allez lier techniquement ces données macro (marques/pays) avec vos données micro (consommateurs individuels).

3. **Reconsidérer la métaphore de la "fleur" :** Bien qu'esthétique, une fleur évoque la nature, la croissance et le bonheur. L'utiliser pour représenter des émissions de CO₂, la pollution de l'eau ou des déchets peut créer une dissonance cognitive (une jolie fleur pour représenter quelque chose de sale). Une métaphore visuelle plus "industrielle" ou "impactante" (nuage, tâche, diagramme de Sankey) pourrait être plus honnête vis-à-vis du message écologique.

### Expliquer ce que vous aimeriez voir (3 suggestions)

1. **Clarifier les critères de classification :** Sur quels critères objectifs allez-vous classer une marque comme "Fast Fashion" ou non dans votre outil ? Le dataset Kaggle semble déjà filtrer certaines marques (Shein, Zara, H&M, etc.). Allez-vous vous limiter strictement à cette liste ? Si oui, précisez-le bien pour ne pas décevoir l'utilisateur qui chercherait d'autres marques.

2. **Gérer la surcharge d'information :** Votre esquisse finale montre à la fois une carte, un graphique multi-lignes (CO₂), un scatter plot (nb achats), et une fleur (critères). Cela fait beaucoup de vues coordonnées, alors que vous critiquez le projet de Fergus Smith pour avoir "trop d'information". Assurez-vous que l'interaction (le "clic" mentionné) filtre bien tous les graphiques simultanément pour ne pas perdre l'utilisateur.

3. **Un tableau de bord cohérent avec sélection de marque :** Un tableau de bord principal qui permet de sélectionner l'une des 5 marques et qui met à jour tous les indicateurs (carte, fleur, graphiques) pour les pays où elle produit, montrant son impact vs. la moyenne des 5 marques. Cela permettrait de garder une cohérence entre toutes les visualisations.