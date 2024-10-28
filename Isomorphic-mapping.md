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
The binary files are located under /isomorphic/mapping and are loaded automatically by the software according to the [[Arguments]] chosen in runtime. 

We use a straight-forward algorithm to generate the mappings:
We iterate over $$2^{k^2}$$ possible graph ids (imagine `k=3`, there are 9 cells in the matrix, thus  $$2^{9}$$ binary numbers).
For each id we build the graph (using _[networkx](https://networkx.org/)_ library), and ignore unconnected graphs. Next, for each valid subgraph, we check if it's isomorphic to any previously found representative graph. If an isomorphic match is found, we add that subgraph to the group (appending to the list). If not we create a new group such that the representative is this current subgraph. 
The process causes that the **representative** ids are the **smallest** ids of each group. 
To check for isomorphism we use networkx `is_isomorphic` implementation. 

This algorithem is **not scaleable for $k>=5$**, and is exponentially long, thus we only have $k<5$ mappings.
Feel free to contact us if you have a suggestion 🙂

In case of creating and saving new mappings (i.e., new binary files), make sure to run from the root folder the repo.

## Detecting large motifs
To detect large motifs (i.e.: $K>=5$) one needs to turn off the `use_isomorphic_mapping` flag, described in [[Arguments]].

There is a conceptual issue when we don’t use isomorphic mappings: we might miss some possible isomorphic subgraphs; while using the mappings **guarantee** to encounter all possible subgraphs (since it was created in such a way that it covered all $$2^{k^2}$$ possible matrixes), without the mappings we encounter only subgraphs found (by the enumeration algorithm) in the actual input network.

This causes us to potentially miss some anti-motifs: the _main_ process creates a list of `Motifs` with the enumeration results (the frequently subgraph list). Given an available isomorphic mappings, it can traverse all possible unique isomorphic subgraphs (13 options for $k=3$, unknown amount for $k>5$) and populate the found motifs accordingly, some will have positive number of appearances and some won’t appear (i.e., 0). 
However, when the isomorphic mappings isn’t available, we can’t traverse it to populate motifs, instead we traverse the enumeration results directly, and populate only **found** motifs, i.e., those with $>0$ appearances, thus we are losing information about potential anti-motifs. 

Two technical problems (which we solve) arise when mapping is not used:
1. The enumeration algorithm needs to work without the mappings. To do that, everytime it encounters a new subgraph (during its enumeration), it needs to **find** the canonical id on its own, thus it is doing the same process that the generation algorithm did: traversing and searching previously found representative graphs.
If the isomorphic mappings were available, finding the canonical id is an O(1) operation by searching the dictionary. 

2. In order to calculate the significance of a candidate motif, i.e., to test whether the number of appearances of that subgraph is greater than chance, we need to **fix** the number of samples of each subgraph in the random networks.
Let’s Imagine that subgraph X has an isomorphic subgraph Y, and let’s assume X is the canonical id (i.e., the smallest number of that same group).
If X was found in the input network, but wasn’t found in one of the random networks, instead Y was found there. Now, because we didn’t use the isomorphic mappings, we don’t know that Y is isomorphic to X (X doesn’t exist in the enumeration of that one random network). To fix that, the `isomorphic.py` has a utility function (`match_two_fsl_id_lists`) that matches two lists of subgraphs’ id and finds the correct mappings. In terms of runtime, note that this function doesn’t need to run O($$2^{k^2}$$), but only on the actual amount of unique subgraphs found. 


## Polarity motifs
Polarity motifs are subgraphs with additional information on the edges. In the nervous system it represents `excitatory` and `inhibitory` synapses. Even a `complex` synapse exists: it has both excitatory and inhibitory function ([paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007974)).
In terms of the graph itself, this means an attribute over the edges, we use `+` for excitatory, `-` for inhibitory and `c` for complex.
This means the isomorphic mappings could be extended to include these polarity attributes over the edges, and indeed we have different binary mapping files for polarity (we support $k<=4$).

Technically, we first create all polarity options (using `itertools.product`) of a given subgraph: there are $$a^{|E|}$$, where a is the number of attributes (either 2 for `+` and `-` or 3 when adding `c` edges), and |E| is the number of edges of that subgraph.  
Then, we use the predefined isomorphic mapping to merge polarity subgraphs which are isomorphic to each other.

Let’s look at an example with 2 polarity attributes: + and -. In the image below, subgraph `6` (fan-out) starts with 4 different polarity subgraphs ($$2^{2}$$): `[+,+, +,-, -,+, -,-]` which are later merged to 3, since `+,-` and `-,+` are isomorphic. 

![image](https://github.com/user-attachments/assets/e99cdf31-673b-4dd3-8981-06eecadffb48)

Note that the isomorhpic mappings are **mandatory** for polarity networks, thus 'large-polarity-motifs' are not supported!
The situation is even worse, creating the isomorphic mappings has exponential runtime, adding polarity to the party makes it even slower! The number of attributes also has an effect on runtime ($$a^{|E|}$$), thus we couldn’t even create mappings for $k=4$ and $a=3$ (i.e., with complex synapses). 
However, we do have mappings for $k=3$ with both $a=2,3$ and $k=4$ with $a=2$.




