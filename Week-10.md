Apparently we are running a bit behind due to the in-class test, so some of the materials on this tutorial may not be covered yet by Wednesday. For my Wednesday class, focus on Q1, Q4, and Q6. 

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
7 1 2 5 4 8 6 3 
```

## Question 3

I will give the answer again, but note that it's pointless to know the answer if you don't know how to do the question. The answer should be 
```
1 3 2 4 
```

## Question 4

You need to read the code, and this should take the majority of your time in this tutorial. My advice is to always start with the smaller classes, and make a note of what they do. So for this code bundle, start by looking at the classes Edge, Vertex, and VertexIDList. 

You are also going to encounter a new type: `Map.Entry<Integer,Boolean>`. It has three main methods:

* `getKey()`
* `getValue()`
* `setValue(V value)`

If you like we can go through an example of this, but if you have done your TreeMap exercises from last week, this should be obvious.

## Question 5

You need to have done Q4 to do this part, because all you need to do is to perform a traversal. Focus on Q6 before attempting this one.

## Question 6

Another modification of the DFS traversal code. 

## The rest of the questions

For the rest of the exercises, I recommend Q8 first, then Q10 to get a better understanding on how to manipulate Graph-related code in Java. Both are coding heavy exercises.