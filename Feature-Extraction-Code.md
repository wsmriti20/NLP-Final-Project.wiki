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
* Children - A dictionary which stores the ID's of a given nodes children. The keys will be the ID's of the child nodes, the value of each key will always be 1. **(Type: Dictionary, integer-valued keys)**

## Tree Class

The _Tree_ class is a structure which allows us to store trees which represents relationships within our sentence. These relationships can either be dependency-structure based or phrase-structure based.

* init:
    * root: Defines the root node of the tree. The ID of the root node is always 1.
    * node_locator: A dictionary which stores node objects. The keys will be the ID's of the nodes contained in the tree, the value of each key will always be 1.
* find_node(_self_, id): A routine which returns the ID of the node if it exists in tree, otherwise returns -1. **(Arguments: Integer; Return Type: Integer)**

* create_child(_self_, parent): A routine which creates a child on a node in the tree defined by the _parent_ ID. If the parent exists, the child is denoted by the highest ID currently plus 1. If the parent does not exist, this returns -1. **(Arguments: Integer; Return Type: Integer)**

* append_data (_self_, _node_, _char_, _mode_): Appends _char_ to phrase (if mode = 0) or pos_tag (if mode = 1) of _node_.  **(Arguments: Integer, String, Integer; Return Type: Void)**

* get_parent (_self_, _node_): Returns the ID of the parent of _node_. **(Arguments: Integer; Return Type: Integer)**

* print_tree (_self_): Prints the current tree. **(Arguments: Void; Return Type: Void)**

## Entailment_System Class

The Entailment_System class is the main class which extracts the data and stores it into a feature vector. This is then going to be stored in a data container.

* init(_self_, _training_set_, _development_set_, _test_set_): This stores the data sets we give it via command line arguments.
    * self.data_set[0] - Training Data
    * self.data_set[1] - Development (Validation) Data
    * self.data_set[2] - Testing Data
    * self.data_frame - **To be replaced with a standard Python array.**

* extract_parse_tree(_self_, _sentence_, _mode_): This is a routine which extracts the parse tree of the sentence. The provided string is given by _sentence_. The _mode_ is set to 0 if a dependency-structure tree is to be extracted, and set to 1 if a phrase-structure tree is to be extracted. If a data point is not formatted correctly, this will return a value of -1. Otherwise, there will be no return value. **(Arguments: String, Integer; Return Type: Integer, Void)**

* read_data(_self_, _index_): This reads the data from one of our three files and stores each feature into _feature_vector_. The _index_ (0 - Training Set, 1 - Development Set, 2 - Test Set) is integer-valued. **(Arguments: Integer; Return Type: Void)**

## How to Use
To use this file, one must call the file from the command line and provide arguments to the locations of the .jsonl files for the training, validation, and testing sets, in that order. For example, if the data is in the same directory as your source file, you would call:

`python source.py snli_1.0_train.jsonl snli_1.0_dev.jsonl snli_1.0_test.jsonl`

Depending on the information you would like to extract from the data, you can modify the read_data function. If you would like to get information from a specific line, you can uncomment 

`if(i == 90):`

    `print(feature_vector[1])`

    `print(self.data_frame[index].loc[90, self.data_frame[index].columns])`

    `break`

and change the if statement based on what data you would like to print from the feature vector for the 90th data point. I would recommend commenting out lines 155-156, as we've already discussed that we will not use data frames due to the slowdown they cause in processing.