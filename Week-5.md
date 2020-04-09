### Game Plan:

1. Zoom recording
2. Review of Comp125 (passing variables and arrays)
3. Submission Question
4. Quicksort 
    - (https://www.jigsawplanet.com/?rc=play&pid=08627f572746)
    - Problems and Subproblems
5. Do rest of questions 

### Question 2

The company database has 10,000 customers sorted by name, 40% of them good customers, and these 
good customers account for 60% accesses to the database. 

You have two options:

1. Put everyone in the same database
2. Put the good customers in one database, and the rest in the second database.

In both cases, we're doing binary search to look for a customer. 

Which one is better?

In the first case, you expect to do log(10000). Nothing special

In the second case, you have two probabilities:

1. 60% of the time, you search for a good customer, so the effort required is:
> 0.6 * log(4000)
2. 40% of the time, you search for a 'not-so-good' customer, and this requires
> 0.4 * (log(4000) + log(6000))

Sadly, the 2nd approach is worse. The provided solution uses log base 10, but using natural log, I get
```
log(10000) = 9.210

0.6 * log(4000) + 0.4 * (log(4000) + log(6000)) = 11.774
```
 
### Question 3 and Question 4

These questions are simple 'design an efficient algorithm' questions, where you should try to minimise
the complexity. I think it should be straightforward and I will let you give it a try.

For Q3(c), when you are thinking O(log n), you should consider binary-search-style divide and conquer.

### Question 5
A simple 'trace the algorithm' question, which should be straightforward:

```
A = {b,d,a,c,e}
merge(A,0,2,4)

invariant: tA [a .. a+(i-a) + (j-mid)-1] is the sorted merge of 
           A[a..i-1] and A[mid..j-1]
```

Here is my implementation of Q3(c):
```
private static int search(int[] arr, int first, int last) {
	
    if (arr[last] > arr[0])
      return arr[last];
		
    while(first + 1 < last) {
      int mid = (first+last)/2;
      if (arr[mid] > arr[last])
	first = mid;
      else 
	last = mid;
    }
    return Math.max(arr[first], arr[last]);
}
```

### Question 6 (Quicksort)

Remember the invariant for quicksort from the lecture notes. I'm going to discuss a 2nd way to do quicksort that is going to lead to Q6.

### Question 7 

This is an interesting discussion question. Yes, it is possible to design a stack that retrieves the minimum element in constant time, as long as you don't have to remove it from the stack when you retrieve it. Otherwise, I don't see how it is possible (and this is contrary to the definition of a stack anyway). 
