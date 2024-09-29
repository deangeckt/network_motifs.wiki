The main classes

## Enumerator
The enumerator is in charge of enumerating (counting) all subgraphs of a given network (it could be the input network or a random network).

The enumerator is implemented in an abstract class (sub_graphs_abc.py) via the class `SubGraphsABC`, this allows different algorithm implementations.

This class has only 1 mandatory method to implement: `search_sub_graphs` which returns an `SubGraphSearchResult` object. This object contains a “fsl” - a ‘frequent subgraph list’ implemented as a dictionary where each key is the subgraph canonical id and the value is its frequency. In addition it also contains a fully mapped fsl, where the value is a list of tuples, representing the actual subgraphs found. 

`SubGraphsABC` as well as its implementations are located under /subgraphs. Each implementation is a different python class which is incharge of its own logic. 

To create a new enumeration algorithm one should create a new python class, inherit from `SubGraphsABC` and implement its methods. Then to use it in the main.py program you need to add a new enum (in types.py) to `SubGraphAlgoName` and use it (in main.py) to point at your new class. 

Lastly, you need to add a new option to `--sub_graph_algorithm` argument, also in main.py.


## Randomizer
The randomizer is in charge of the ...

## Statistical significance
This class is in charge