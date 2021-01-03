This class represents a support object for the "shortestPath" method,<br />
at the "shortestPathDist" method the graph is tested to find the shortest path between vertices.<br />
Each vertex thas is found in this way is preserved by this object in order to know which vertex was "his parent"<br />
 on the way and what is the weight of the edge between them.<br />

### **Features:**<br />
Each graph has some features, such as:

• **_id_**- represents the node's id, each node has his own id number.<br />
• **_dis_**- represents shortest path between vertices.<br />
• **_parent_**- represents his parent at the path.<br />
• **_flag_**- represents a sing if the node was checked.<br />

### **The methods in the class:**<br />
**___init__(self, id: int):_** - Constructs a Map with a basic fields.<br />
**___lt__(self, other):_** - Defines the behaviour of the less-than operator.<br />
**___gt__(self, other):_** - Defines the behaviour of the greater-than operator.<br />
**___eq__(self, other):_** - Defines the behaviour of the equality operator.<br />
**___str__(self) -> str:_** - Return a string (str) representation of the Map.<br />
**___repr__(self) -> str:_** - Return a string (repr) representation of the Map.<br />