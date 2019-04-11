## Introduction

An ontology is representation of objects, concepts, entities, etc. and their relation to other objects, concepts, and entities. An ontology can be thought of as a graph connecting any node to its relatives. Ontologies are generally used to store information about the world. For example, from the word "fork," we can navigate to "utensil" using an ontology. This specific type of hierarchy consisting of an object and the broader class of which it belongs is called a _hypernym_. A _hyponym_ denotes this hierarchy in reverse.

The most famous ontologies include:

* Wikipedia
* Google (Snippets)
* WordNet

![](https://enterprise-knowledge.com/cms/assets/uploads/2017/02/Ontology_Design.png)

Figure 1: Example of an ontology representing relationships between companies. In the ontology, employee _Bob Jones_ is a hyponym of company _Widgets, Inc._ They are connected by an employer-employee relationship.

> Image courtesy of https://enterprise-knowledge.com/cms/assets/uploads/2017/02/Ontology_Design.png

_WordNet_ is of particular interest as it is an ontology of the English language. It compiles synonyms into groups called _synsets_. WordNet is accessible through the Python Natural Language ToolKit (NLTK) for easy integration with existing code.

To reiterate, the main use case of ontologies is knowledge representations. Ontologies offer a robust way to store information and concepts in a hierarchical structure, similar to how humans store information. Pairing an ontological knowledge representation with a neural net can produce a very knowledgable chatbot. Ontological representations are also very useful for machine translation, where one word can map to multiple words or phrases, and one phrase can map onto one word. A word node could have connections to word node with similar meanings. Conversation can be thought of as an English to English translation, or a regular sequence to sequence mapping, so ontologies can be a very powerful tool when developing a deep learning model. 

An chatbot backed by an ontology has two main advantages.