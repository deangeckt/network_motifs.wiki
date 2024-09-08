# Network motif detection software
The main python entry is motif_search_main.py (will refer to as _main.py_) which can be ran via any shell / script in a command-line-argument fashion:
```
motif_search_main.py —help                    					
```

One can also run the software via a python IDE such as [pycharm](https://www.jetbrains.com/pycharm/), or via a script (example is located under /scripts) for an automated process (e.g.; run on the same network with a different synapse threshold values in a loop fashion).
In any case, it is **mandatory** to run from the **root** folder.

The output of the software depends on the [[Arguments]]. Most commonly would be to store the results in a bin result file for later analysis. In any case, the software will print out logs describing the: input network’s properties (#nodes, #edges, #degrees, etc…), the motif-criteria parameters, the enumeration and randomizer algorithms used, and finally the motif table. 
Note that all logs can be extracted via the binary file at any time.

Detecting motifs includes the following steps
1. Enumerate the frequency of each subgraph (size k) of the input network
2. Generate random networks (based on the input network). For each random graph, enumerate the frequency of each subgraph
3. Test for a statistical significance of each subgraph

![image](https://github.com/user-attachments/assets/b06ab4a6-ae24-4c5e-9045-4e6aebde2748)

Each step is implemented in one of the [[Main Classes]], and the logic is glued together in main.py.

## Data structures
The [[Data structures]] are the core of the software and later affect the post processing analysis as well. 

They are defined either via python Enum or via [Pydantic](https://docs.pydantic.dev/latest/) (an external python famous package), which can be thought of as a ‘class’ without function (like C structure).

They are located under /utils/types.py

## Isomorphic mappings
Explain what is this class, what are the mapping files, etc.. what happends when not using it (next section?)

## Detecting large motifs
To detect large motifs (i.e.: K>=5) one needs to turn off the use_isomorphic_mapping flag.
In this case the enumeration algorithm will be notified that the isomorphic mapping is not available. Every time the algorithm will increment the canonical counter of a new subgraph (i.e., the isomorphic counter), it will **find** the canonical id of that subgraph, iterating on the frequency list. (if the isomorphic mapping was available, finding the canonical id is an O(1) operation by searching the dictionary). 




# Network motif post analysis:
These utilities are mostly jupyter notebook (python code) located under /post-motif-analysis folder.
They require a binary output file(s) to work: