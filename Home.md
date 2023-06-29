# Information on [a basic map navigation program](https://github.com/JaysonBam/Basic_Navigation_Algorithm)
## Graphs
 Basic knowledge of graphs and graph theory was obtained [here](https://en.wikipedia.org/wiki/Graph_theory#:~:text=In%20mathematics%2C%20graph%20theory%20is,also%20called%20links%20or%20lines), and a more mathematical view on graph (discrete mathematics) was obtained [here](https://en.wikipedia.org/wiki/Graph_theory#:~:text=In%20mathematics%2C%20graph%20theory%20is,also%20called%20links%20or%20lines).

## Storing the graphs data (nodes and vertesis) in 3 main ways.
we can base our differnt methots on the number of nodes. Edges are based on the number of nodes, but nodes are based on the edges. (there are between 0 and (n(n-1))/2 for non-directed and between 0 and n(n-1) for directed egdes, where n is the number of nodes) We can thus store nodes in a linear array. But how do we store edges?
### 1.[Edge list](https://en.wikipedia.org/wiki/Edge_list)
We can store each edge in a list v={(a1,b1,c1),(a2,b2,c2),...} where a is the start node, b is the end node and c is the weight it carries. The positive of this methot is, is that it takes very the minimum amount of memory required, but the time-cost operation is very costly. we have to search threw whole list to find which nodes are connected to eachother.
### 2.[Adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix)
a popular methot of storing egde data is using a adjacency matrix, a 2D matric. For Info on how the array is set up, can be seen on the adjacency matrix link. The time-cost operation is very optimized because we dont need to search an array to see if a edge exist, and hat its weight is, the position of the egde in the array is A[node1,node2]. but it takes a lot of memory to store the data. The memory size required grows parabolicly as the node increase. we can asume that the more nodes are added the more scares the egdes are populated, and the more space innificiant it becames comepared to a edge list.
### 3.[Adjacency list](https://en.wikipedia.org/wiki/Adjacency_list)

 