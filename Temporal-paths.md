
# Temporal paths

Various functions for calculating optimal path trees.

## Fastest path durations
><a href="#calculate_fastest_path_durations">calculate_fastest_path_durations</a>(graph, root...)

## Shortest path lengths
><a href="#calculate_shortest_path_lengths">calculate_shortest_path_lengths</a>(graph, root...)

<br></br>

<h3 id="calculate_fastest_path_durations">calculate_fastest_path_durations</h3>
Returns a dictionary where the keys are node labels and the values are the duration of the fastest path- i.e. the path which minimizes elapsed time- to all other nodes from a given root. Unreachable nodes have fastest path duration set to infinity.

Our implementation for calculating fastest temporal path durations is based on the algorithm as specified in "Path Problems in Temporal Graphs" (Wu et al. 2014), found here: https://www.vldb.org/pvldb/vol7/p721-wu.pdf. Their algorithm takes as input a temporal graph (rather than, say, a static expansion) and returns the duration of the fastest time-respecting paths to all other nodes.


| Parameter | Type           | Description  |
|--         |--              |-- |
|graph      | TemporalDiGraph|A directed temporal graph.   |
|root| string|The node label for a node to use as root. |
|interval  | tuple/List     |A tuple of intervals (pairs of start and end times) for the temporal graph to be restricted to. Example: ((0,3), (5,7))   |

**Returns**:
fastest_path_durations : dict
&emsp; &emsp;The durations of the fastest paths to all other nodes from the root node. For 
&emsp; &emsp;example: {A: 0, B: 2, C: 4, D: inf...}```

<h3 id="calculate_shortest_path_lengths">calculate_shortest_path_lengths</h3>
Returns the closeness centralities of nodes in a temporal graph.

Returns a dictionary where the keys are node labels and the values are the lengths of the shortest path- i.e. the paths which minimize traversal time- to all other nodes from a given root. Unreachable nodes have shortest path length set to infinity.

Our implementation for calculating shortest temporal path durations is based on the algorithm as specified in "Path Problems in Temporal Graphs" (Wu et al. 2014), found here: https://www.vldb.org/pvldb/vol7/p721-wu.pdf. Their algorithm takes as input a temporal graph (rather than, say, a static expansion) and returns the total traversal time of the shortest time-respecting paths to all other nodes.

| Parameter | Type           | Description  |
|--         |--              |-- |
|graph      | TemporalDiGraph|A directed temporal graph.   |
|root| string|The node label for a node to use as root. |
|interval  | tuple/List     |A tuple of intervals (pairs of start and end times) for the temporal graph to be restricted to. Example: ((0,3), (5,7))   |

**Returns**:
shortest_path_lengths : dict
&emsp; &emsp;The overall traversal time of the shortest paths to all other nodes from the root 
&emsp; &emsp;node. For example: {A: 0, B: 2, C: 4, D: inf...}

