# Gephi

* Maintenance/Life-cycle Concerns
Quoting an issue that I raised earlier, the gephi project and toolkit do not appear to be maintained nor does there seem to be anyone interested in reviving the project. "@cckuhlman as you have suggested, Gephi may be a quick and easy to build a tool to convert graph files into vizualations. It is imminently do-able to mock this up in time for the net.science demo. However, we need a long term plan to ensure that the "graph-plot" feature, as I am calling this for now, does not become a broken dependency for net.science. The Gephi Toolkit does not appear to be actively maintained, and in fact, the core maintainers even suggested in 2018 that people search for alternatives."

* Layout Issues
The Gephi toolkit API that I was using was not layouting plots in an interpretable manner; this may have been an error on my part. However, I have been unable to fix the issue.

* Distribution Issues
The large number of dependencies packaged with Maven ( a DevOps tool that I am not too familiar with) is a concern for distributing the graph-plot applet.

# Graphviz

* Strong CLI (command-line interface)

Graphviz is a distributed as a CLI although it also has a Python API and APIs for other languages. The [CLI is easy to use](https://graphviz.org/doc/info/command.html). It involves choosing a layout algorithm, `algo`, and calling `algo -Tn(num_iterations) -O(output file) -T(output type) my_graph.dot`. This CLI could easily be utilized to produce the graph-plot functionality using a driver bash file and experimentation with optional Graphviz flags. I don't think using pygraphviz (_the Python API_) will be beneficial since this tool exists.

* Runtime
 I had some issues with run-time on my machine, but after running on Rivanna, I determined that this was simply the low resources on my local machine.  

* Input Format
As far as I can tell, graphviz requires that we give provide input graphs in the _dot_ format. The _dot_ format is a markup-language specific to graphviz and would likely necessitate extra conversion on most graphs if the graph-plot is used during the meta-data extraction process.

* _sfdp_ Error
The layout algorithm recommended for larger graphs, _sfdp_, has an error in the current release installed on Rivanna. They patched it in a pull-request, but I am not sure the patch is in the current release.

# igraph

* Input Format
igraph is not as limited by input formats as Graphviz. Below is a list of graph reading methods [from their website](https://igraph.org/python/doc/api/nameIndex.html#R):
* Read_DL - igraph._igraph.GraphBase.Read_DL
* Read_Edgelist - igraph._igraph.GraphBase.Read_Edgelist
* Read_GML - igraph._igraph.GraphBase.Read_GML
* Read_GraphDB - igraph._igraph.GraphBase.Read_GraphDB
* Read_GraphML - igraph._igraph.GraphBase.Read_GraphML
* Read_GraphMLz - igraph.Graph.Read_GraphMLz
* Read_Lgl - igraph._igraph.GraphBase.Read_Lgl
* Read_Ncol - igraph._igraph.GraphBase.Read_Ncol
* Read_Pajek - igraph._igraph.GraphBase.Read_Pajek
* Read_Pickle - igraph.Graph.Read_Pickle
* Read_Picklez - igraph.Graph.Read_Picklez
* Read_Picklez 0 - igraph.Graph.Read_Picklez 0

If this will be used in metadata extraction, being able to accept TTables would be highly beneficial. _Ipso facto_, I tested igraph on un-attributed edgelist (=snap TTables), and it worked. 

* Runtime 
About the same as graphviz. Note that it worked on my low resource local machine whereas graphviz did not. 

* Layout
igraph provides an automatic layout mode as well as many of the same algorithms as graphviz. 

* _python-igraph_ (Python API)
A driver code for Lucas to use will need to be created using _python-igraph_. However, my experience with the API so far is that this will not be more work than using the graphviz CLI because we still need to tune the arguments to the CLI and choose the a good layout algorithm.

**TODO, 24 May 2021**

- Chris needs to get ~10 graphs to Henry to generate plots for specific graph instances.
- This might be useful in deciding one (or a few) graph layouts that are useful.  (These might have to be altered in the future, but could be a start.)



