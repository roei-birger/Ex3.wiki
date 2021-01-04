**The *GraphAlgoInterface* interface is implemented in *GraphAlgo*:**<br />
The GraphAlgo object contains a graph to design the algorithms on.<br />

### **Features:**<br />
Each GraphAlgo has some features, such as:

• **_my_g_**- represents a graph.<br />
• **_path_**- represents the shortest path between vertices.<br />

### **The methods in the class:**<br />
**___init__(self):_** - A default constructor and preforms a shallow copy graph.<br />
**_get_graph(self) -> DiGraph:_** - Returns the DiGraph at the GraphAlgo.init.<br />
**_load_from_json(self, file_name: str) -> bool:_** - This function loads a graph to graph algorithm from JSON format file.<br />
**_save_to_json(self, file_name: str) -> bool:_** - This function saves the directed weighted graph to the given file name - in JSON format.<br/>
**_shortest_path(self, id1: int, id2: int) -> (float, list):_** - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.<br />
**_shortest_path_dist(self, id1: int, id2: int) -> float:_** - Returns the length of the shortest path between two vertexes on the graph using shortest_path method.<br />
**_connected_component(self, id1: int) -> list:_** - Returns the Strongly Connected Component(SCC) node list of the given node id using BFS Algorithm.<br />
**_connected_components(self) -> List[list]:_** - Returns the list all the Strongly Connected Component(SCC) in the graph using connected_component method.<br />
**_plot_graph(self) -> None:_** - Plots the graph by using matplotlib.<br />


