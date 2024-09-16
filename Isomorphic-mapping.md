## Definition
Two graphs G = (V,E) and H = (V′,E′) are said to be isomorphic if there exists a bijective function f between V and V′ such that for each edge (u,v) ∈ E there exist an edge (f(u), f(v)) ∈ E′.

For example, the following two graphs are isomorphic with the The isomorphism (mapping):
a => B, b => A, c => C.

The above graph's id is `38` and the bottom is `44`.

![image](https://github.com/user-attachments/assets/b59c52e0-e606-49b2-a1cb-0edc8f59f5e5)

## Subgraph id
We represent each graph’s id with a unique numeric value, sometimes called the **canonical** id, and stems from its own adjacency matrix.
Since we store only 1’s and 0’s (either the edge exists or it doesn’t) in the adjacency matrix, we use it to gain a binary number, by flattening the matrix (row after row).
The decimal value of this binary number is the unique graph id. 

For example: the following matrix

$$
\begin{bmatrix}
0 & 1 & 1 \\ 
0 & 0 & 1 \\
0 & 0 & 0
\end{bmatrix}
$$

has the flatten number `011001000`, flip (read from right-to-left) it to get the binary number: `000100110` which is `38` in decimal.

## Data structure
The Isomorphic mappings we use, are a structural representation of isomorphic graphs.

We use 2 dictionaries. The first contains ids as keys, and each value is the list of isomorphic ids to that key. The key is chosen to be the smallest id of that set of isomorphic graphs (there can be more than 2).
The second dictionary is a simple key-value pair, where the key is some graph id, and the value is the smallest id of its isomorphic set.

For instance, there are 6 isomorphic subgraphs of graph 38 above. In the first dictionary, for the key 38, the list would be: `[38, 44, 104, 134, 194, 200]`. 
In the second dictionary, for each id in this list (acting as key), the value is 38.

We use these mappings in the enumeration algorithm when counting the appearances of subgraphs, as described in [[Main classes]].

## Generate mappings
Since these mappings are generic we generate them in advance, i.e., before we run a network-motif detection, and save the results in a binary format.
Both the generation and (later) loading of these binary files are all done via a single class: `IsomorphicMotifMatch` which is located under /isomorphic/isomorhpic.py.

We use a straight-forward algorithm to generate the mappings:
We iterate over $$2^{k^2}$$ possible graph ids (imagine `k=3`, there are 9 cells in the matrix, thus  $$2^{9}$$ binary numbers).
For each id we build the graph (using _[networkx](https://networkx.org/)_ library), and ignore unconnected graphs. Next, for each valid subgraph, we check if it's isomorphic to any previously found representative graph. If an isomorphic match is found, we add that subgraph to the group (appending to the list). If not we create a new group such that the representative is this current subgraph. 
The process causes that the **representative** ids are the **smallest** ids of each group. 
To check for isomorphism we use networkx `is_isomorphic` implementation. 

This algorithem is **not scaleable for k=5**, and is exponentially long, thus we only $K<5$ mappings,
Feel free to contact us if you have a suggestion 🙂

## Detecting large motifs
To detect large motifs (i.e.: $K>=5$) one needs to turn off the `use_isomorphic_mapping` flag, in [[Arguments]].



There are 2 issues we solve via two different moudles:





