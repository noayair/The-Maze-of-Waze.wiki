The pacakeg contain in 3 class 


**The EdgeData** class represents the set of operations applicable on a directional edge(src,dest) in a (directional) weighted graph.

The edge consists of-

src- the node from which I came.
dest- a node to which I go.
weight- the weight of the edge.
info- indicates which node I came from, used for functions in Graph_Algo.
tag- indicates if I was already at this edge or not, used for functions in Graph_Algo

**The NodeData** class represents the set of operations applicable on a node (vertex) in a (directional) weighted graph. 

The node consists of- 

key- the id of the node.
weight- the weight of the node.
location- the location of the node.
info- indicates which node I came from, used for functions in Graph_Algo.
tag- indicates if I was already at this vertex or not, used for functions in Graph_Algo.
HashMap<Integer,edge_data>- hash map of all the edges that emerge from the node.

**The Dgraph class** represents a directional weighted graph. in this class you can build a graph, add new nodes, connect 2 nodes, remove nodes or edges from the graph and to get the number of the nodes and edges that in the graph and a list of them.

The Dgraph consists of- 

node_hash - is a collection of HashMap of nodes in the graph.
counter - count the number of changes that made in the graph.

