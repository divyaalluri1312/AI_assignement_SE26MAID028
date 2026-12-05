# AI-Based Personalized Travel Planner

## Problem Statement

Develop an AI-based travel planning system using existing
knowledge bases to recommend tourist attractions, food,
personalized itineraries and estimated travel expenses.

## Objective

To build a knowledge-based tourism recommendation system
for Hyderabad using Wikidata and Neo4j.

## Tools and Technologies

- Python
- Google Colab
- Wikidata
- SPARQL
- Neo4j Aura
- Cypher Query Language
- Pandas
- Requests

## Methodology

1. Extract tourist attraction data from Wikidata using SPARQL.
2. Convert the extracted information into a structured dataset.
3. Connect Google Colab with Neo4j.
4. Construct a tourism knowledge graph.
5. Include food recommendations and estimated travel costs.
6. Collect user preferences and budget.
7. Generate personalized travel itineraries.
8. Visualize the knowledge graph using Neo4j.

## Knowledge Graph

### Entities

- City
- TouristPlace
- Category
- Food

### Relationships

| Relationship | Description |
|---|---|
| HAS_PLACE | Connects cities with tourist attractions |
| BELONGS_TO | Connects attractions with categories |
| FAMOUS_FOR | Connects cities with popular food items |

## System Architecture

Wikidata → SPARQL → Data Extraction → Neo4j Knowledge Graph
→ Recommendation Engine → Personalized Travel Plan

## User Inputs

- Travel budget
- Number of travel days
- Tourist interests
- Food preferences

## Expected Output

- Recommended tourist attractions
- Day-wise travel itinerary
- Food recommendations
- Estimated transportation and food expenses
- Total expenditure
- Remaining budget

## Knowledge Source

Tourism information is collected from Wikidata.

https://www.wikidata.org/

Food recommendations and travel costs are manually
included for demonstration purposes.

## Repository Files

- `travel_planner.ipynb` - Python implementation
- `hyderabad_tourist_places.csv` - Tourism dataset
- `screenshots/` - Knowledge graph and output visualizations

## Limitations

The system uses estimated costs and rule-based
recommendations. Live prices, accommodation expenses
and optimized travel routes are not included.

## Conclusion

This project demonstrates the application of knowledge
graphs and existing knowledge bases in developing
personalized AI-based travel recommendation systems.
