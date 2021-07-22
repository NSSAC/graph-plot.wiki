Welcome to the graph-plot wiki!

# Tool Observations

Please the following [document](https://docs.google.com/document/d/1cO8gVrZcLKV2le0PA7YmsMvGddArZegLIc2vz681EW4/edit?usp=sharing).


# New Feature Requests (from @ss-ravi,@cckuhlman )
Graph Visualization Features

These features should also work together, e.g., plotting node and edge labels on an ego node and its neighbors, and scale node sizes by k-core number.

1. Plot subgraph of a graph
* Given:
   * a graph
   * a set of nodes of the graph
   * Whether to keep isolated nodes in plot.
* Required:
   * plot all edges that are formed with these nodes
2. Plot ego node and neighbors:
* Given:
   * A graph
   * One node
* Required:
   * plot all edges that are incident on this node.
3. Plot node labels on graph
* Given:
   * A graph with node labels.
* Required:
   * Types of node labels
   * Node IDs
   * Some attribute of the node (only the attribute)
   * Only the node attribute
   * Node attribute and node ID
4. Plot edge labels on graph
* Given:
   * A graph with edge labels.
* Required:
   * Node IDs
   * Specified label on edge
* Scaling by other node properties such as:
   * K-core
   * Clustering coefficient
