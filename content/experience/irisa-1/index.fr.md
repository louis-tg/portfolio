+++
title = "Développeur full-stack"
description = "Développement et maintenance d'une **plateforme numérique complète** (full-stack) pour une **bibliothèque de partitions**, intégrant une *base de données graphe* (Neo4j) pour permettre une recherche avancée basée sur les caractéristiques musicales"
weight = 4

[extra]
name = "IRISA - Institut de Recherche en Informatique et Systèmes Aléatoires"
contract = "Stage"
local_image = "/content/experience/media/logo_irisa.png"
duration = "2024 (2 mois)"
location = "Lannion"

github = "https://github.com/skrid-platform"
card_links = [
  { url = "/media/stage_skrid_louis_poster.pdf", text = "Poster", icon = "pdf" },
]

bullets_description = [
    "Amélioration de l'**interface utilisateur**",
    "Réécriture du programme de convertion MEI vers graphe",
    "Renforcement de l'**architecture du système** (API, ajout de fonctionnalités, factorisation)",
    "Les contributions à cette plateforme ont directement soutenu la **recherche académique**, menant à sa présentation dans de multiples publications et à l'obtention d'un Prix du Meilleur Article lors de la conférence RCIS 2025",
]

tags = ["javascript", "Vue.js", "Python", "neo4j"]
+++

Développement et maintenance d'une **plateforme numérique complète** (full-stack) pour une **bibliothèque de partitions**, intégrant une *base de données graphe* (Neo4j) pour permettre une recherche avancée basée sur les caractéristiques musicales

- Amélioration de l'**interface utilisateur** en concevant un échelle de couleurs pour quantifier les résultats, et en implémentant la pagination notamment, permettant de **fluidifier l'expérience utilisateur**
- Modernisation du **pipeline d'ingestion de données** en réécrivant un **parseur MEI** (XML) complexe et lent, initialement en Java, en un **service Python orienté objet**, améliorant significativement l'efficacité de la conversion des partitions en format graphe
- Renforcement de l'**architecture du système** en améliorant l'API et par l'**ajout de fonctionnalités,** tout en **factorisant et maintenant** le frontend Skrid
- Les contributions à cette plateforme ont directement soutenu la **recherche académique**, menant à sa présentation dans de multiples publications et à l'obtention d'un Prix du Meilleur Article lors de la conférence RCIS 2025


Poster résumant le stage :
![Poster](/media/stage_skrid_louis_poster.png)

Example de partition et son graphe associé :
![Music score](media/music_score_corres_to_graph.png)
![Graph representing the music score](media/graph_research.png)

Interface du SGBD Neo4j :
![neo4j interface](media/neo4j_example.png)

Interface de recherche (entrée avec un piano) :
![Search interface](media/skrid_search.png)

Page des résultat d'une recherche :
![Search results](media/skrid_results_big.png)

Détail d'un résultat, avec l'échelle de couleurs :
![Search result](media/skrid_result.png)
![Search result with explanation](media/expl_approx_matching_v1.jpg)

Interface pour la documentation technique :
![Technical documentation](media/doc.png)
