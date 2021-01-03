 This class represents the set of operations applicable on a node (vertex) in a directional weighted graph.<br />
    The vertex's neighbors and the connected edges are implemented by dictionary for high efficiency.<br />

### **Features:**<br />
Each node has some features, such as:

• **_id_**- each node has his own id number.<br />
• **_tag_**- represents the node's tag .<br />
• **_info_**- represents the node's info .<br />
• **_myLocation_**- 3D location on the graph .<br />
• **_myNeighbors_**- dictionary of all the node's neighbors in the Graph.<br />
• **_inEdges_**- dictionary of all the nodes connected to (into) the node.<br />
• **_outEdges_**- dictionary of all the nodes connected from the node.<br />

### **The methods in the class:**<br />
**___init__(self, id: int, tag: int = 0, location: tuple = None):_** - Constructs a NodeData with the same details that was received.<br />
**___str__(self) -> str:_** - Return a string (str) representation of the NodeData.<br />
**___repr__(self) -> str:_** - Return a string (repr) representation of the NodeData.<br />
**___repr__(self) -> str:_** - Return a string (repr) representation of the NodeData.<br />
**_hasNi(self, node_id: int) -> bool:_** - Return true if there's an edge between the vertices.<br />
**_addNi(self, node, weight: float) -> bool:_** - This function creates an edge between this vertex and node_data (t).<br />
**_removeNode(self, node) -> bool:_** - Removes the node and the edges between this vertex and others.<br />
**_getWeight(self, dest: int) -> float:_** - Return the weight of the edge.<br />
**___eq__(self, o: object) -> bool:_** - Return true if this NodeData is the same as the NodeData; false otherwise.<br />
