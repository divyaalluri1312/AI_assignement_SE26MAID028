# University Academic Knowledge Graph

## Problem Statement

Study knowledge graphs and explore tools for graph
construction, storage, querying, ontology modelling,
semantic reasoning and visualization.

## Objective

To develop a university academic knowledge graph
using Neo4j, Protégé, Gephi and Python.

## Introduction

A knowledge graph represents information through
entities, attributes and relationships.

Knowledge is represented using triples consisting
of a subject, predicate and object.

Example:

Student → ENROLLED_IN → Artificial Intelligence

## System Architecture

Data Collection → Entity Identification →
Relationship Modelling → Graph Construction →
Storage and Querying → Semantic Reasoning →
Visualization

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Neo4j | Graph storage and querying |
| Cypher | Graph query language |
| Protégé | Ontology modelling |
| HermiT | Semantic reasoning |
| Gephi | Graph visualization |
| RDFLib | RDF and OWL generation |
| NetworkX | Graph construction and analysis |
| Matplotlib | Python visualization |
| Google Colab | Implementation environment |

## Graph Entities

- Student
- Professor
- Course
- Department
- ResearchArea

## Graph Relationships

| Relationship | Description |
|---|---|
| ENROLLED_IN | Student enrolled in a course |
| TEACHES | Professor teaches a course |
| GUIDED_BY | Student guided by a professor |
| RESEARCHES | Professor works in a research area |
| BELONGS_TO | Person belongs to a department |
| OFFERED_BY | Course offered by a department |

## Implementation

### Part 1 - Neo4j

Construct a university property graph using nodes,
labels, properties and relationships.

Cypher queries retrieve:

- Student enrollment information
- Professor research interests
- Student and mentor relationships
- Department information
- Indirect academic relationships

### Part 2 - Protégé

Develop an OWL ontology containing the following
classes:

- Person
- Student
- Professor
- Course
- Department
- ResearchArea

Student and Professor are subclasses of Person.

Object properties represent relationships between
individuals. HermiT supports semantic reasoning,
while DL queries retrieve ontology information.

### Part 3 - Gephi

Import graph nodes and edges using CSV files.

Apply ForceAtlas2 layout and category-based node
coloring to visualize academic relationships.

### Part 4 - Python Visualization

Use NetworkX and Matplotlib to construct, analyze
and visualize the university knowledge graph.

## Other Knowledge Graph Tools

| Category | Tools |
|---|---|
| Graph Databases | Neo4j, Memgraph, JanusGraph |
| Cloud Graph Databases | Amazon Neptune, Azure Cosmos DB |
| RDF Stores | AllegroGraph, GraphDB |
| Knowledge Extraction | LlamaIndex, LangChain, GliNER, Infernotus, ContextClue |
| Ontology Modelling | Protégé, TopBraid Composer |
| Visualization | Gephi, Kumu, Linkurious |
| Personal Knowledge Graphs | Obsidian, TheBrain |

## Repository Files

- `university_knowledge_graph.ipynb` - Python implementation
- `university.owl` - University ontology
- `nodes.csv` - Graph node dataset
- `edges.csv` - Graph relationship dataset
- `university_gephi.gephi` - Gephi project
- `university_graph.png` - Python visualization
- `university_gephi_graph.png` - Gephi visualization
- `screenshots/` - Implementation outputs

## Conclusion

The project demonstrates knowledge representation
using property graphs and semantic ontologies.

Neo4j enables graph storage and querying, Protégé
supports ontology modelling and reasoning, and
Gephi enables network visualization and analysis.
