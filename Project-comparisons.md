**_Compare projects:_**<br />

As part of the project we compared the algorithms we built against  the  solutions of  networkX  and  Ex2 project.<br />  
To compare we produced four random graphs (100,10000,100000,1000000 vertices) with different amount of vertices.<br />
In each code we "loaded" the same four graphs and ranthealgorithms on them.<br />
The test is designed to test and compare the running times and correctness of the algorithms in each of the graph's exercises.<br />

	**Example of a graph of 100 vertices + image**

**_Workspace:_**<br />

_The comparisons we made  with hp pavilion  16GB RAM i7 processor<br />_

- The examination of the graph built by a python was performed in the vicinity of Paicharam.<br />
- The examination of the graph built by Java was performed in an intelligent environment.<br />
- The examination of the graph built at Netwerx was  carried out in the  vicinity of Paicharam.<br />

**_Functions tested:_**<br />

**_shortest_path_** - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm.<br />
**_connected_component_** - Return the Strongly Connected Component(SCC) node list of the given node id using bfs Algorithm.<br />
**_connected_components_** - Return the list all the Strongly Connected Component(SCC) in the graph using connected_component method.<br />

These functions were chosen because they are implemented by algorithms designed to optimize running times designed to be high,<br />
 including Diaxtra  and BFS.<br />

**_Test results:_**<br />
The parameters we tested are the correctness of the algorithm and runtimes.<br />
After the test we found that the results of all the algorithms came out the same when tested on the same graphs.<br />
A table of comparisons has been tested for each graph that shows a comparison between runtimes and each workspace.

_result for 100 vertices with 100 edges:_

| |  Python | Java| networkX|
| :------|  :------|:-----|:------|
|  **_load_**   | 0.0082s    |0.047s|0.00043s|
|    **_shortest path_**    | 0.00s   |0.004s|0.00s   |
|    **_connected component_**   | 0.001s|0.001s|0.00s|
|   **_connected components_**   | 0.001s|0.002s|0.001s|

_result for 10000 vertices with 10000 edges:_

| |  Python | Java| networkX|
| :------|  :------|:-----|:------|
|  **_load_**   | 0.105s    |0.184s|0.086s|
|    **_shortest path_**    | 0.00s   |0.00s|0.001s   |
|    **_connected component_**   | 0.004s|0.04s|0.038s|
|   **_connected components_**   | 0.393s|0.165s|0.053s|

_result for 100000 vertices with 100000 edges:_

| |  Python | Java| networkX|
| :------|  :------|:-----|:------|
|  **_load_**   | 0.655s    |0.401s|0.554s|
|    **_shortest path_**    | 0.004s   |0.00s|0.00s   |
|    **_connected component_**   | 0.047s|0.019s|0.01s|
|   **_connected components_**   | 9.14s|3.239s|0.414s|

_result for 1000000 vertices with 1000000 edges:_

| |  Python | Java| networkX|
| :------|  :------|:-----|:------|
|  **_load_**   | 8.9s    |6.09s|7.39s|
|    **_shortest path_**    | 1.18s   |0.046s|0.111s   |
|    **_connected component_**   | 0.557s|0.24s|0.19s|
|   **_connected components_**   | 26.08s|6.416s|5.904s|


**_Conclusions:_**<br />
After an in-depth investigation, we concluded that the algorithms produced by Networks were noticeably the most efficient.<br />

Mitzvah graph illustrating the overall comparison between the three workspaces tested -<br />

                   **Diagram**