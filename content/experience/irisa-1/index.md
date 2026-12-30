+++
title = "Full-stack developer"
description = "Developed and maintained a **full-stack** digital **music library platform**, utilizing a *graph database* to enable advanced searching and score retrieval based on musical characteristics"
weight = 4

[extra]
name = "IRISA - Institut de Recherche en Informatique et Systèmes Aléatoires"
contract = "Internship"
local_image = "/content/experience/media/logo_irisa.png"
duration = "2024 (2 months)"
location = "Lannion, France"

github = "https://github.com/skrid-platform"
card_links = [
  { url = "/media/stage_skrid_louis_poster.pdf", text = "Poster", icon = "pdf" },
]

bullets_description = [
    "Drove **UI improvements**",
    "Refactored a critical MEI **file conversion program**",
    "Enhanced **system architecture** (API development, feature integration, factoring)",
    "Contributions directly supported **ongoing academic research**, leading to its inclusion in multiple papers and earning a Best Paper Award at RCIS 2025",
]

tags = ["javascript", "Vue.js", "Python", "neo4j"]
+++

Developed and maintained a **full-stack** digital **music library platform**, utilizing a *graph database* to enable advanced searching and score retrieval based on musical characteristics

- Drove **UI improvements** by designing a **color-scaled** results page and implementing **pagination**, significantly improving the **user experience** for score matching
- Modernized the core **data ingestion pipeline** by rewriting a complex, slow Java **MEI parser** into a clean, **object-oriented Python service**, drastically improving conversion efficiency for music scores into graph format
- Enhanced **system architecture** through API development and feature integration, while also factoring and maintaining the Skrid frontend application
- Contributions directly supported **ongoing academic research**, leading to its inclusion in multiple papers and earning a Best Paper Award at RCIS 2025


Poster summarizing the internship:
![Poster](/media/stage_skrid_louis_poster.png)

Example of a music score and its graph representation:
![Music score](media/music_score_corres_to_graph.png)
![Graph representing the music score](media/graph_research.png)

Neo4j SGBD interface:
![neo4j interface](media/neo4j_example.png)

Search interface (piano input):
![Search interface](media/skrid_search.png)

Result of a search, with pagination and coloured notes:
![Search results](media/skrid_results_big.png)

Detail of a matching score from the result page, with the colour scale:
![Search result](media/skrid_result.png)
![Search result with explanation](media/expl_approx_matching_v1.jpg)

Technical documentation interface:
![Technical documentation](media/doc.png)
