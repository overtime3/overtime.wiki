# Centrality

Algorithms for computing centrality of nodes in graphs in *Overtime*.

## Degree
><a href="#temporal_degree">temporal_degree</a>(graph, labels...)

## Closeness
><a href="#temporal_closeness">temporal_closeness</a>(graph, optimality...)

## Betweenness
><a href="#temporal_betweenness">temporal_betweenness</a>(graph, optimality...)

## PageRank
><a href="#temporal_pagerank">temporal_pagerank</a>(graph, alpha...)

<br></br>

<h3 id="temporal_degree">temporal_degree</h3>
Returns the temporal degree centralities of nodes in a temporal graph.

Here, temporal degree centrality is the average of a nodes' degree over the snapshots of the graph in a given time interval. Degree may refer to in-degree, out-degree, or both.

| Parameter | Type           | Description  |
|--         |--              |-- |
|graph      | TemporalGraph  |A temporal graph or its subclasses.   |
|labels     | list           |A list of node labels to calculate centralities for. Default is all nodes in the temporal graph. Example: ["A", "B", "C", ...]   |
|intervals  | tuple/List     |A tuple of intervals (pairs of start and end times) for the temporal graph to be restricted to. Example: ((0,3), (5,7))   |
|in_out     | string         | What type of degree centrality to use. Can be "in" for in-degree, "out" for out-degree. Leave unspecified for undirected graphs where normal degree centrality is default.  |
|add_data   | bool           |Whether to add the centrality values to the data attributes of the nodes in the nodes collection.   |

**Returns**:
temporal_degree : dict
&emsp; &emsp;The temporal degrees of the nodes. For example: {A: 1.3, B:1.2, C:2.5, ...}

**Examples**:
```
graph = TemporalGraph('test_network', data=CsvInput('./network.csv'))
degree_values = degree_centrality(graph, labels=["A", "B", "C"], intervals=((1, 5), (8, 10)))
```

<h3 id="temporal_closeness">temporal_closeness</h3>
Returns the closeness centralities of nodes in a temporal graph.

This implementation for calculating temporal closeness centralities utilizes an algorithm for calculating fastest/ shortest path durations/ lengths outlined in "Path Problems in Temporal Graphs" (Wu et al. 2014), found here: <a href="https://www.vldb.org/pvldb/vol7/p721-wu.pdf">[link]</a>. Our algorithm takes as input a temporal graph (rather than, say, a static expansion) and returns the temporal closeness centrality of all nodes in the graph- that is, the normalized sum of reciprocal distances from each node to all other nodes. Temporal closeness centrality can be based on multiple notions of optimal path, and as such this algorithm can be executed using either the "shortest" or "fastest" notions of optimal path as outlined in Buß et al. (2020). Normalization is applied as seen in "Temporal Node Centrality in Complex Networks" (Kim and Anderson, 2011), found here: <a href="https://www.cl.cam.ac.uk/~rja14/Papers/TemporalCentrality.pdf">[link]</a>, or is somewhat adapted from this source.

| Parameter | Type           | Description  |
|--         |--              |-- |
|graph      | TemporalGraph  |A temporal graph or its subclasses.   |
|optimality | string         |Concept of optimal path in a temporal graph to be used. Can be "fastest" or "shortest".   |
|labels     | list           |A list of node labels to calculate centralities for. Default is all nodes in the temporal graph. Example: ["A", "B", "C", ...]   |
|intervals  | tuple/List     |A tuple of intervals (pairs of start and end times) for the temporal graph to be restricted to. Example: ((0,3), (5,7))   |
|normalize  | bool           | Enable normalization. Normalization factor depends on whether cent_evo or sum_evo, or a combination of both, are enabled.  |
|cent_evo   | bool           |Enable centrality evolution. Returns centrality values at each snapshot/ timestep, rather than a centrality value for the whole lifetime of the graph. 
|sum_evo| bool           |Enables centrality evolution and sums the values to provide a single metric representing how central a node is over time.
|add_data   | bool           |Whether to add the centrality values to the data attributes of the nodes in the `Nodes` collection. 

**Returns**:
temporal_closeness : dict
&emsp; &emsp;The temporal closeness centralities of the nodes. For example: {A: 1.3, B:1.2, C:2.5, ...}

**Examples**:
```
graph = TemporalGraph('test_network', data=CsvInput('./network.csv'))
closeness_values = closeness_centrality(graph, optimality="fastest", labels=["A", "B", ...], intervals=((1, 5), (8, 10)), sum_evo=True)
```

<h3 id="temporal_betweenness">temporal_betweenness</h3>
Returns the betweenness centralities of nodes in a temporal graph.

This implementation for calculating temporal betweenness is based on an algorithm detailed in "Algorithmic Aspects of Temporal Betweenness" (Buß et al. 2020), found here: <a href="https://arxiv.org/pdf/2006.08668.pdf">[link]</a> . Their algorithm takes as input a temporal graph (rather than, say, a static expansion) and returns the temporal betweenness centrality of all nodes in the graph. Temporal betweenness centrality can be based on multiple notions of optimal path, and as such this algorithm can be executed using either the "shortest" or "shortest-foremost" notions of optimal path as outlined in Buß et al. (2020). Normalization is applied with respect to the size of the graph. It should be noted that this  implementation assumes a traversal time of 1 for all edges of the input graph.

| Parameter | Type           | Description  |
|--         |--              |-- |
|graph      | TemporalGraph  |A temporal graph or its subclasses.   |
|optimality | string         |Concept of optimal path in a temporal graph to be used. Can be "fastest" or "shortest".   |
|intervals  | tuple/List     |A tuple of intervals (pairs of start and end times) for the temporal graph to be restricted to. Example: ((0,3), (5,7))   |
|normalize  | bool           | Enable normalization. Normalization factor depends on whether cent_evo or sum_evo, or a combination of both, are enabled.  |
|add_data   | bool           |Whether to add the centrality values to the data attributes of the nodes in the `Nodes` collection. 

**Returns**:
temporal_betweenness : dict
&emsp; &emsp;The temporal betweenness centrality of the nodes. For example: {A: 12.0, B: 1.2, C: 2.5...}

**Examples**:
```
graph = TemporalGraph('test_network', data=CsvInput('./network.csv'))
betweenness_values = betweenness_centrality(graph, optimality="fastest", intervals=((1, 5), (8, 10)), normalize=True)
```
<h3 id="temporal_pagerank">temporal_pagerank</h3>
Returns the temporal PageRank score of nodes in a directed temporal graph.

This implementation for calculating temporal PageRank scores utilizes an algorithm outlined in "Temporal Pagerank" (Rozenshtein & Gionis, 2016), found here: <a href="https://link.springer.com/chapter/10.1007/978-3-319-46227-1_42">[link]</a> . Their algorithm takes as input a temporal graph  (rather than, say, a static expansion) and returns the temporal PageRank score of all nodes in a graph across time. It is based on the random walk interpretation of PageRank with temporal information incorporated. PageRank scores depend on the time input to the algorithm, and as such the relative order of PageRank scores changes over time reflecting "concept drift", where the importance of a node may change in a temporal network with increasing time.

| Parameter | Type           | Description  |
|--         |--              |-- |
|graph| TemporalDiGraph |A directed temporal graph.|
|alpha| float |Damping factor; probability of intitiating new walk from current node.|
|beta| float (0, 1] |Transition probability.|
|intervals| tuple/List |A tuple of intervals (pairs of start and end times) for the temporal graph to be restricted to. Example: ((0,3), (5,7))|
|t| int|A timepoint in the network for the PageRank calculation to end at.|

**Returns**:
pagerank : dict
&emsp; &emsp;The PageRank score of each node. For example: {A: 0.15, B: 0.19, C: 1.41, ...}

**Examples**:
```
graph = TemporalGraph('test_network', data=CsvInput('./network.csv'))
pagerank_values = temporal_pagerank(graph, alpha=0.85, beta=1.0, t=16, intervals=((1, 5), (8, 10)))
```
