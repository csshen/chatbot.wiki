# Ontology Based Chatbots

An ontology is representation of objects, concepts, entities, etc. and their relation to other objects, concepts, and entities. An ontology can be thought of as a graph connecting any node to its relatives. Ontologies are generally used to store information about the world. For example, from the word "fork", we can navigate to "utensil" using an ontology. This specific type of hierarchy is called a hypernym. The most famous ontologies include:

* Wikipedia
* Google (Snippets)
* WordNet

![](https://enterprise-knowledge.com/cms/assets/uploads/2017/02/Ontology_Design.png)

Figure 1: Example of an ontology

***

 WordNet is of particular interest as it is an ontology of the English language. It compiles synonyms into groups called "synsets." WordNet is accessible through the Python NLTK (Natural Language ToolKit) for easy integration with existing code.

An ontology based chatbot/model DialogFlow is not as robust as one based on an RNN. Ontology based models are used more in dialog agents, such as those made in DialogFlow, in which the conversation has a clear goal and is bounded. RNNs are preferable when dealing with more dynamic conversation as they can adapt with input.