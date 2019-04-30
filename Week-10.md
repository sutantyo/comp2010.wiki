<!--Apparently we are running a bit behind due to the in-class test, so some of the materials on this tutorial may not be covered yet by Wednesday. For my Wednesday class, focus on Q1, Q4, and Q6.--> 

The topics:

1. Depth-First Traversal
2. Breadth-First Traversal
3. More coding, which is important for your assignment (or your education in general)

Some graph properties and jargons you need to know:

1. Cycles: cyclic, acyclic
2. Connectedness (components)
3. Neighbours (degree, in-degree, out-degree)

## Question 1

Please try this yourself, with pen and paper. You can then use the code bundle to try it. 

My advice when it comes to BFS and DFS is this: do not underestimate it. Draw your stack or queue and trace through it carefully (mark the graph as you visit a node), because it is very easy to make a mistake.

<!--- 1 2 5 4 7 8 6 3 --->

## Question 2

The answer should be 
```
7 5 3 2 1 4 6 
```
(I did that quickly, let me know if I messed up)

## Question 3

I will give the answer again, but note that it's pointless to know the answer if you don't know how to do the question. The answer should be 
```
1 2 3 7 5 4 8 6
```
(I did that quickly, let me know if I messed up)

## Question 4

You need to read the code, and this should take the majority of your time in this tutorial. My advice is to always start with the smaller classes, and make a note of what they do. So for this code bundle, start by looking at the classes `Edge`, `Vertex`, and `VertexIDList`. 

You are also going to encounter a new type: `Map.Entry<Integer,Boolean>`. It has three main methods:

* `getKey()`
* `getValue()`
* `setValue(V value)`

Here is an example:
```java
  TreeMap<String,Integer> tm = new TreeMap<>();		
  tm.put("Sean", 7);
  tm.put("Nano", 9);
  tm.put("Mime", 10);
  tm.put("Alpha",5);
		
  Iterator<Map.Entry<String, Integer>> it; 
  it = tm.entrySet().iterator();
  while (it.hasNext()) {
    Map.Entry<String, Integer> pairs = it.next();
    System.out.println(pairs);
    System.out.print(" " + pairs.getKey());
    System.out.print(" " + pairs.getValue());
    System.out.println();
  }
```
Alternatively, you can use for-each loop as follows:		
```java
for (String s : tm.keySet()){
  System.out.println(s + " " + tm.get(s));
}
```

Once you get a feel of the three smaller classes, it's time to give the class `Graph` a read. Start with the class attributes:
```
private TreeMap<Integer, Vertex> m;
// Graph implemented using a TreeMap: key is vertex id label,
// value is the vertex object, which contains the adjacency list
// for that vertex

private Integer numEdges;
private Iterator<Map.Entry<Integer, Vertex>> gIt;
```

Recall that the class `Vertex` has these main attributes:
```java
public class Vertex{
  ...
  Integer id; // Vertex label
  VertexIDList adjs; // List of neighbours
  Boolean marked;  // Used to indicate previously visited
  Integer num; 
  ...
}
```
and that `VertexIDList` just extends `TreeMap<Integer, Boolean>`.

Do you need to use the exact same code structure for your assignment? Probably not, but the key idea here is to understand how Java can be used to represent a graph data structure.

For the question itself, here is the main code you need to understand/use/modify:
```java
public void depthFirstTraversalRec1(Integer v) {
// PRE: v is the id of a vertex in the graph
// POST: Prints out a depth-first traversal of a graph
//         (for just the connected component containing v)
		
  // Recursive version of DFT
  System.out.print(" " + v);
  getVertex(v).setMarked(); // get vertex object with id v,
                            // indicate visited by setting marked
  VertexIDList adjList = getVertex(v).getAdjs();
		            // get adjacency list representing neighbours
  Iterator<Integer> vIt = adjList.iterator();
  while (vIt.hasNext()) {   // iterate over neighbours
    Integer nextVertex = vIt.next();
    if (!getVertex(nextVertex).isMarked())  // if neighbour hasn't been visited
      depthFirstTraversalRec1(nextVertex); // visit it
  }
}
```

## Question 5

You need to have done Q4 to do this part, because all you need to do is to perform a traversal. Focus on Q6 before attempting this one.

Here's a solution:
```java
public Integer findDegreeMoreThanK(Integer v, Integer k) {
  getVertex(v).setMarked(); // get vertex object with id v, mark it
  VertexIDList adjList = getVertex(v).getAdjs(); // get neighbours
  Iterator<Integer> vIt = adjList.iterator();

  Integer number_so_far = 0;
  while (vIt.hasNext()) {   // iterate over neighbours
    Integer nextVertex = vIt.next();
    if (!getVertex(nextVertex).isMarked())  // if neighbour hasn't been visited
    number_so_far = number_so_far + findDegreeMoreThanK(nextVertex,k); // visit it
  }
  if (adjList.size() >= k)
    return 1 + number_so_far; 
  else 
    return number_so_far;
}
```

## Question 6

Another modification of the DFS traversal code. 

## The rest of the questions

For the rest of the exercises, I recommend Q8 first, then Q10 to get a better understanding on how to manipulate Graph-related code in Java. Both are coding heavy exercises.
-->