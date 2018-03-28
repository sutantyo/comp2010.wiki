I don't have much to write this week because it is a lot easier to explain things on the whiteboard. Plus, you will get solutions next week anyway. At least this week you have time to try things out yourself.

## Question 1

The company database has 10,000 customers sorted by name, 40% of them good customers, and these 
good customers account for 60% accesses to the database. 

You have two options:

1. Put everyone in the same database
2. Put the good customers in one database, and the rest in the second database.

In both cases, we're doing binary search to look for a customer. 

Which one is better?

In the first case, you expect to do log(10000). Nothing special

In the second case, you have to probabilities:

1. 60% of the time, you search for a good customer, so the effort required is:
> 0.6 * log(4000)
2. 40% of the time, you search for a 'not-so-good' customer, and this requires
> 0.4 * (log(4000) + log(6000))

Sadly, the 2nd approach is worse. The provided solution uses log base 10, but using natural log, I get
```
log(10000) = 9.210

0.6 * log(4000) + 0.4 * (log(4000) + log(6000)) = 11.774
```
 
## Question 2 and Question 3

These questions are simple 'design an efficient algorithm' questions, where you should try to minimise
the complexity. I think it should be straightforward and I will probably let you give it a try.

For Q1(c), when you are thinking O(log n), you should consider binary-search-style divide and conquer.

## Question 4

A simple 'trace the algorithm' question, which should be straightforward:

```
A = {b,d,a,c,e}
merge(A,0,2,4)

invariant: tA [a .. a+(i-a) + (j-mid)-1] is the sorted merge of 
           A[a..i-1] and A[mid..j-1]
```

## Question 5 and 6 (Quicksort)

Remember the invariant for quicksort from the lecture notes. I'm going to discuss a 2nd way to do quicksort that is going to lead to Q6.

