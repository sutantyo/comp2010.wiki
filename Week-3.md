## Loop invariants

Hopefully you have a feel of what a loop invariant is by now. Here are the examples that we discussed, and see if you remember the loop invariants.

1. Walking 10 metres, using `step_1_metre()` function
2. Searching for the largest element in the array
3. Sorting an array using insertion sort or selection sort
4. Finding x^n

## VLSI chips design (good guys vs bad guys)

Quite a few students had problems understanding this example from last year, so I thought I'd try to demystify it a little. It is actually very simple. I'm not going to repeat the description here, so please give it a read Week 2 lecture notes. 

Some mathematical notation:
```
S is the set of ALL chips 
C is a subset of S, and all chips in C are the same as each other
S\C means the set of S after you remove elements in C
   e.g. if S = {1,2,3,4,5}, C = {1,2}, then S\C = {3,4,5}
|S| is the order of S, which basically means the number of elements in the set S
```

Run the algorithm using the following input: {B, B, B, G, G, G, G}, where B denotes a bad chip, and G denotes a good chip.
Remember that there's always `|S/2| + 1` good chips in the S. 

The participation question 






