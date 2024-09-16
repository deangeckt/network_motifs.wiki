## Definition:
Two graphs G = (V,E) and H = (V′,E′) are said to be isomorphic if there exists a bijective function f between V and V′ such that for each edge (u,v) ∈ E there exist an edge (f(u), f(v)) ∈ E′.

For example, the following two graphs are isomorphic with the The isomorphism (mapping):
a => B, b => A, c => C.
![image](https://github.com/user-attachments/assets/b59c52e0-e606-49b2-a1cb-0edc8f59f5e5)

## Subgraph id
We represent each graph’s id with a unique numeric value that stems from its own adjacency matrix.
Since we store only 1’s and 0’s (either the edge exists or it doesn’t) in the adjacency matrix, we use it to gain a binary number, by flattening the matrix (row after row).
The decimal value of this binary number is the unique graph id. 

For example:
![Matrix](https://latex.codecogs.com/svg.latex?\begin{bmatrix}0%20&%201%20&%201%5C%200%20&%200%20&%201%5C%200%20&%200%20&%200%5C%0A\end{bmatrix})
The binary number is `011001000`, which is `38` in decimal.


For example:

$$
\begin{bmatrix}
0 & 1 & 1 \\
0 & 0 & 1 \\
0 & 0 & 0
\end{bmatrix}
$$

The binary number is 011001000 which is in turn 38 in decimal. 

