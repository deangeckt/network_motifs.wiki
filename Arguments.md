# Arguments

This page provides an overview of the command-line arguments available for configuring and running the program. The arguments are designed to control various aspects of the network analysis, including input files, algorithms, and filtering criteria.

## Command-Line Arguments

### General Arguments

- `-rs`, `--random_seed`
  - **Description:** Random seed for the entire program.
  - **Type:** Integer
  - **Default:** `42`

### Output Files

- `-lf`, `--log_file`
  - **Description:** File path to save log results.
  - **Type:** String
  - **Default:** `None`

- `-bf`, `--bin_file`
  - **Description:** File path to save binary results.
  - **Type:** String
  - **Default:** `results/example.bin`

### Input Files

- `-it`, `--input_type`
  - **Description:** The type of the input network.
  - **Type:** String
  - **Choices:** `['simple_adj_txt', 'worm_wiring_xlsx', 'polarity_xlsx', 'durbin_txt', 'multilayer', 'graph', 'binary_network_file']`
  - **Default:** `worm_wiring_xlsx`
  - **Required:** No

- `-inf`, `--input_network_file`
  - **Description:** File path of the input network.
  - **Type:** String
  - **Default:** `networks/data/Cook_2019/SI 2 Synapse adjacency matrices.xlsx`

- `-ing`, `--input_network_graph`
  - **Description:** A graph: list of strings (tuples) where each is an edge, in the format: `["1 2" "2 3" ...]`
  - **Type:** List of Strings
  - **Default:** `["a e", "a d", "b e", "c d", "d a", "d c", "d d", "e a", "e b", "e c", "e f", "f f"]`
  - **Nargs:** `+`

### Run Arguments

- `-rmc`, `--run_motif_criteria`
  - **Description:** Run full motif search with motif criteria tests.
  - **Type:** Boolean
  - **Default:** `False`
  - **Action:** `store_true`

- `-sa`, `--sub_graph_algorithm`
  - **Description:** Sub-graph enumeration algorithm.
  - **Type:** String
  - **Choices:** `['mfinder_i', 'mfinder_ni', 'fanmod', 'triadic_census', 'specific']`
  - **Default:** `fanmod`

- `-k`, `--k`
  - **Description:** The size of sub-graph / motif to search in the enumeration algorithm.
  - **Type:** Integer
  - **Default:** `3`

- `-sim`, `--sim`
  - **Description:** The maximum size of control size in the SIM search algorithm.
  - **Type:** Integer
  - **Default:** `1`

- `-uim`, `--use_isomorphic_mapping`
  - **Description:** Run (pre motif search) isomorphic sub-graphs search.
  - **Type:** Boolean
  - **Default:** `True`
  - **Action:** `store_true`

- `-asl`, `--allow_self_loops`
  - **Description:** Allow self loops in the (pre motif search) isomorphic sub-graphs search.
  - **Type:** Boolean
  - **Default:** `False`
  - **Action:** `store_true`

### Neuronal

- `-st`, `--synapse_threshold`
  - **Description:** Filter neurons with >= # synapses (only in neuron networks files).
  - **Type:** Integer
  - **Default:** `15`

- `-fsy`, `--filter_syn_type`
  - **Description:** Filter synapse type, supported in durbin and worm_wiring networks.
  - **Type:** String
  - **Choices:** `['chem', 'gap', 'all']`
  - **Default:** `chem`

- `-fsx`, `--filter_sex_type`
  - **Description:** Filter sex type, supported in durbin and worm_wiring networks.
  - **Type:** String
  - **Choices:** `['herm', 'male']`
  - **Default:** `herm`

- `-fnrn`, `--filter_nerve_ring_neurons`
  - **Description:** Filter the neuronal connectome with only the (180) nerve ring neurons.
  - **Type:** Boolean
  - **Default:** `False`
  - **Action:** `store_true`

### Polarity

- `-fp`, `--filter_polarity`
  - **Description:** Polarity: filter neurons with polarity.
  - **Type:** List of Strings
  - **Choices:** `['+', '-', 'no pred', 'complex']`
  - **Default:** `['+', '-']`
  - **Nargs:** `+`

- `-fpn`, `--filter_prim_nt`
  - **Description:** Polarity: filter neurons with primary neurotransmitter.
  - **Type:** List of Strings
  - **Choices:** `['Glu', 'GABA', 'ACh', 0]`
  - **Default:** `['Glu']`
  - **Nargs:** `+`

### Monoamines

- `-fma`, `--filter_monoamines`
  - **Description:** Monoamines: filter neurons with MA transmitter.
  - **Type:** List of Strings
  - **Choices:** `['dopamine', 'octopamine', 'serotonin', 'tyramine']`
  - **Default:** `['octopamine']`
  - **Nargs:** `+`

### Randomizer

- `-r`, `--randomizer`
  - **Description:** Main randomizer algorithm in a full motif search.
  - **Type:** String
  - **Choices:** `['markov_chain', 'nerve_ring_markov_chain', 'erdos_renyi', 'barabasi']`
  - **Default:** `markov_chain`

- `-na`, `--network_amount`
  - **Description:** Amount of random networks to generate in a full motif search.
  - **Type:** Integer
  - **Default:** `1000`

- `-sf`, `--switch_factor`
  - **Description:** Number of switch factors done by the markov chain randomizer.
  - **Type:** Integer
  - **Default:** `10`

### Motif Criteria

- `-a`, `--alpha`
  - **Description:** Motif criteria alpha for testing p-value significance.
  - **Type:** Float
  - **Default:** `0.01`

- `-ft`, `--frequency_threshold`
  - **Description:** Motif criteria frequency threshold test.
  - **Type:** Float
  - **Default:** `0.1`

- `-ut`, `--uniqueness_threshold`
  - **Description:** Motif criteria uniqueness threshold test.
  - **Type:** Integer
  - **Default:** `3`

- `-uut`, `--use_uniq_criteria`
  - **Description:** Whether to use the uniqueness test.
  - **Type:** Boolean
  - **Default:** `False`
  - **Action:** `store_true`

This document provides a detailed overview of each command-line argument available for configuring the network analysis program, allowing users to tailor the behavior of the program according to their specific needs.