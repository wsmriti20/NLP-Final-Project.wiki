## Outline

Below is a description of the functionality of the _source.py_ code as of 11/25/2020.

This source file contains three classes, denoted as _Node_, _Tree_, and _Entailment_System_. The first two serve as helper classes to the latter. These functions are meant to extract the nine main features from each line in the data file and place them into a list:
* _feature_vector[0]_ - Gold Label (Entailment, Neutral, or Contradiction)
* _feature_vector[1]_ - Sentence 1 (Premise) 
* _feature_vector[2]_ - Sentence 2 (Hypothesis)
* _feature_vector[3]_ - Dependency-Structure Tree of Sentence 1
* _feature_vector[4]_ - Dependency-Structure Tree of Sentence 2
* _feature_vector[5]_ - Phrase-Structure Tree of Sentence 1
* _feature_vector[6]_ - Phrase-Structure Tree of Sentence 2
* _feature_vector[7]_ - Word Count of Sentence 1
* _feature_vector[8]_ - Word Count of Sentence 2

This a bulleted-list of the structure of the code:
* Node
    * init(_self_, _id_, _parent_, _pos_tag_, _phrase_)
* Tree
    * init(_self_)
    * find_node(_self_, id)
    * create_child(_self_, parent)
    * append_data (_self_, _node_, _char_, _mode_)
    * get_parent (_self_, _node_)
    * print_tree (_self_)
* Entailment_System
    * init(_self_, _training_set_, _development_set_, _test_set_)
    * extract_parse_tree(_self_, _sentence_, _mode_)
    * read_data(_self_, _index_)

## Node Class

The _Node_ class is meant to be used within the _Tree_ class. It stores data for the parsed trees. Each node has the following information:
* ID - An integer which ranges from 1 to the length of the tree, serving as an identifier. **(Type: Integer)**
* Parent - An integer which stores the ID of the node which is the parent of the given node instance. **(Type: Integer)**
* Part-of-Speech Tag - If the tree for which this node is contained in is a phrase-structure tree, then this stores the POS tag of the given node. **(Type: String)**
* Phrase -  If the tree for which this node is contained in is a phrase-structure tree, this will store a single word if the associated node is a leaf node, otherwise it will be blank. If the tree for which this node is contained in is a dependency-structure tree, it may store a group of words. **(Type: String)**

## Tree Class

The _Tree_ class is a structure which allows us to store trees which represents relationships within our sentence. These relationships can either be dependency-structure based or phrase-structure based.

* init(_self_):
    Instance Variables
    *ROOT: 
* find_node(_self_, id)
* create_child(_self_, parent)
* append_data (_self_, _node_, _char_, _mode_)
* get_parent (_self_, _node_)
* print_tree (_self_)