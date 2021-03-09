## Loop invariants

Hopefully you have a feel of what a loop invariant is by now. Here are the examples that we discussed, and see if you remember the loop invariants.

1. Walking 10 metres, using `step_1_metre()` function
2. Searching for the largest element in the array
    - in class: 
3. Counting the number of odd integers in the array
    - in class: `count` is the number of odd integers in `A[0..i-1]`
4. Sorting an array using insertion sort or selection sort
    - the new array is always sorted (not properly done this one)
5. Finding x^n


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

I don't think it's easy to come up with an invariant for this loop, and if I didn't see it from the lecture, I don't know
if I would've come up with the same one. My first thought would be, `C contains the good chip`, which is obviously wrong 
(can you think of a scenario why?). The correct loop invariant is: more than half (or half plus one?) of the chips in `C union A[i .. n-1]` are good. 

The participation question on finding the majority element is very similar, and of course it works only when
there is a majority. The invariant given by Annabelle is something like, "the set `C union A[i..n-1]` has
the same majority as `A[0..n-1]`, where C is the analogue of the C we used earlier (will explain in class). 
The exact wording is

"Let B consist of the collection of items in A[i.. n-1] together with count items of value m. Then the majority in B is the same as the majority in A[0..n-1] AND it occurs at least (count+n-i)/2 + 1 times in B." (if you submit this, you'll definitely getting a 0 from me for participation).





