## Hash Table

What you need to know:

1. What is hashing? 
    * transform key to index
2. Why do you hash?
3. How do you hash?
    * division: use modulo
    * folding: split into parts, then add them up
    * mid-square: square value and take middle digits
    * extraction: pick some digits, e.g. take first digit and last two
    * radix: convert to different base
3. Linear probing vs quadratic probing
4. How to insert
5. How to delete (put -1)

Plan today:

1. Spend a bit of time on linear and quadratic probing
2. Try the coding part yourself (Q3,Q4 or Q6,Q7)
3. Spend half of the tutorial on Q8 and Q9 (coding)

## Question 1

* Insert 26, 10, 12, 102, 39, 40
* Delete 39 
* Insert 15, 38

It should be simple to do, you should try it yourself and show me your solution. In probing, you use the next available space, so it should be pretty straightforward.

<!--- the final answer should be  26,38,40,15,0,0,0,0,0,0,10,102,12 --->

## Question 2

Can you see why this code is bad?

```java
  while (a[pos] != key && a[pos] != 0)
    pos = (pos + 1) % N; // wrap around
```

Answer: what happens when your array is full? How do you fix it?
<!--- add (count < N) to make sure you only do it N times --->

## Question 3 and 4

Complete the `insert()` and `delete()` function. The code should be similar to the one above. Keep in mind what happens on deletion (i.e. you use -1). 

## Question 5

Quadratic probing tries to insert at +1, -1, +4, -4, +9, -9, and so on. It might not be so interesting to do Q5 with the same input as Q1, since the answer will pretty much be the same. I suggest inserting {26,39,52,65,78,91} instead (i.e. always get a collision). You should end up with
```
[26, 39, 0, 91, 65, 0, 0, 0, 0, 78, 0, 38, 52]
```

## Question 6 and 7

I'm going to show a bit of the solution to make this part easier for you: have a global array quadprobe, then in the constructor for the quadratic hashing class, have
```java
if (N % 2 == 0)
  quadProbe = new int[N+1];
else
  quadProbe = new int[N];

int j = 1;
quadProbe[0] = 0;
while (j < N) {
  quadProbe[j] = ((j+1)/2) * ((j+1)/2); 
  quadProbe[j+1] = -quadProbe[j];
  j = j+2;
}
```
Now when you're trying to insert/find, use the quadProbe array to get +1, -1, +4, -4, and so on.

Another thing you have to manage is when you have to subtract a number on the index, e.g. suppose N = 13 (i.e. mod 13), and you have to try -16. Of course you cannot have index 13-16 = -3, so how do you ensure this won't happen? How do you ensure the index is always positive?

## Question 8 

Start by completing `countWords(..)` and then move on `mergeSubsetCount(..)`. It might be useful for your assignment.

The key methods you should use are, from `TreeMap` class:
```
put()
get()
containsKey()
```

I also suggest using a smaller dictionary to test your code.

## Question 9

More coding exercises using maps. 

## Question 10

Recall how heapsort works, and see why it is O(n log n). If you want to sort in descending order, this can be done naturally using maxHeap. If you want to sort in descending order, you can do this naturally using minHeap.

What if you want to sort in descending order using maxHeap though?
