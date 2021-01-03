**The *GraphInterface* interface is implemented in *DiGraph*:**<br />
 This object represents a directional weighted graph.<br />

- Every graph contains a map of all its vertexes,<br />
- Every graph contains a counter of the number of the vertex in the graph,<br />
- Every graph contains a counter of the number of edges,<br />
- Every graph contains and a counter of the number of changes that were made on the graph.<br />

### **Features:**<br />
Each graph has some features, such as:

• **_mc_**- represents a counter of the number of changes that were made on the graph.<br />
• **_edge_size_**- represents  a counter of the number of edges.<br />
• **_node_size_**- represents a counter of the number of the vertex in the graph.<br />
• **_vertices_**- dictionary of all the nodes in the graph.<br />

### **The methods in the class:**<br />
**___init__(self):_** - A default constructor.<br />
**___str__(self) -> str:_** - Return a string (str) representation of the DiGraph.<br />
**___repr__(self) -> str:_** - Return a string (repr) representation of the DiGraph.<br />
**_get_node(self, node_id: int) -> NodeData:_** - Return the node of this key, null if none.<br />
**_v_size(self) -> int:_** - Return the number of vertices (nodes) on the graph.<br />
**_e_size(self) -> int:_** - Return the number of edges on the graph.<br />
**_get_all_v(self) -> dict:_** - Rreturn a dictionary of all the nodes in the graph.<br />
**_all_in_edges_of_node(self, id1: int) -> dict:_** - Return a dictionary of all the nodes connected to (into) the node.<br />
**_all_out_edges_of_node(self, id1: int) -> dict:_** - Return a dictionary of all the nodes from the node.<br />
**_get_mc(self) -> int:_** - Return the Mode Count of the changes made on the graph.<br />
**_add_edge(self, id1: int, id2: int, weight: float) -> bool:_** - This function makes an edge from id1 to id2.<br />
**_add_node(self, node_id: int, pos: tuple = None) -> bool:_** - Add a new node to the graph with the node_id that was received.<br />
**_remove_node(self, node_id: int) -> bool:_** - The function passes over all the neighbors of the vertex and removes the common edges.<br />
**_remove_edge(self, node_id1: int, node_id2: int) -> bool:_** - This function removes the edge that exists between two vertexes.<br />
