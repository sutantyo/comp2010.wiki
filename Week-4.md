## Submission question from Week 3

For the loop invariant question, the goal of this question is to get you to use a loop invariant to 
show that the code is doing what it is supposed to do. So if the question assesses whether or not
you know how to use the loop invariant, then you **need** to restate the loop invariant.
Don't just say, "according to the loop invariant, etc, etc" without stating the
loop invariant explicitly, since we cannot work out whether you actually used the 
loop invariant or just examine what the code is doing. 

Plus, you can assume that the loop invariant is correct, because it is given to you (you were told that
it IS the loop invariant). A few submissions says that the loop invariant is correct because the code 
terminates or that it is doing the right thing. Obviously this is the other way around!

## Divide and Conquer

### Question 1

```
public static int fastExp(int p, int N) {
// PRE: N >= 0  
// POST: returns p^N
  int x= p;
  int y= 1;
  int n= N;

  while ( n > 0 ) {
  // invariant: y*x^n == p^N
    count++;
    if (n%2 == 0) { 
      x= x*x; 
      n= n/2;
    }
    else { 
      y= y*x; 
      n= n-1;
    }    
  }
  return y;
}
```
How can you improve this code?

What is the complexity of this code? What is the recurrence relation (what do I mean by this ...)?

### Question 2

Q2 is asking if squaring is faster than multiplying, and the answer is yes:
```
(a+b)*(c+d) = a*c + b*c + b*d + c*d (requires 4 multiplication)

(a+b)*(a+b) = a*a + 2 * (a*b) + b*b (requires 3 multiplication)
```
By the way, why are we writing multiplication of as (a+b)*(c+d)? Isn't it just a * b? How do you think
multiplication of big number is performed (think recursion).

There is something called Karatsuba algorithm for multiplication: https://en.wikipedia.org/wiki/Karatsuba_algorithm

Roughly:
```
(a * 10^m + b) * (c * 10^m + d) = (a*c) 10^2m + (a*d + b*c)^10^m + c*d
```
but
```
(a+b)*(c+d) = a*c + a*d + b*c + b*d
so
(a*d + b*c) = (a+b)*(c+d) - a*c - b*d
```
so really
```
(a * 10^m + b) * (c * 10^m + d) = (a*c) 10^2m + ((a+b)*(c+d) - a*c - b*d)^10^m + c*d
```
You are replacing '2 multiplication and 1 addition' with 1 multiplication and 4 addition.

### Question 3

The difference equation (or rather, recurrence relation) here is
```
T(n) = T(n/2) + O(n)
```
which is O(n log n) (similar to mergesort). I will illustrate this in class. Note that you can do this in 
O(n), 


## Dynamic Programming

### Fibonacci

The canonical example for dynamic programming is computing the n-th fibonacci number.
Recall that in a fibonacci sequence, the n-th number is the sum of the (n-1)-th and (n-2)-th 
number, i.e.
```
1, 1, 2, 3, 5, 8, 13, 21, 34, 55, ...
```
It is not something you do recursively, because you will be computing the same things and things again,
e.g. if f(n) = the n-th fibonacci number, n >= 1, then
```
f(7) = f(6) + f(5) 
     = f(5) + f(4) + f(4) + f(3) 
     = f(4) + f(3) + f(3) + f(2) + f(3) + f(2) + f(2) + f(1)
```
which of course is a stupid way to do this! We notice that we are computing the same value again and again.
Finding the n-th fibonacci number is a clear example that we have overlapping subproblem.

> contrast this with divide and conquer; do you have overlapping subproblems with binary search?
> mergesort?

Therefore it makes sense to compute these subproblems once, and then store the value somewhere.
You can do this top-down (memoisation) or bottom-up (tabulating), but for 225 we're not really going 
to care so much about this.

So, let's do the bottom-up version: to compute f(n), you only need to compute f(1) once, f(2) once, and so on:
```
int a = 1;
int b = 1;
for(int i = 0; i < n-2; i++){
  int temp = b;
  b = a + b;
  a = temp;
} 
return b;
```

> Question: can you write the above code without using variable `temp`?

> Question: can you modify the recursive approach to use dynamic programming?

Reference: https://www.geeksforgeeks.org/?p=12635

### Longest Common Subsequence

The next problem is about finding the longest common subsequence (Q8-10 in Week 3, repeated as Q4-6 in Week 4).
Given two strings "abcab" and "abbca", can you find the longest common subsequence?

It seems trivial when you have a couple of short strings, but what about in these:
```
CATAGTTTGGGCATGTTTCCCTTGTAGGTGTGAAACCACTTAGCTTCGCGCCGTAGTCCTAAAGGAAAACCTAT
```
and
```
CTACGTTGACACACCTACACTGCTCGAAGTAAATATACGAAGCGCGCGGCCTGGCCGGAGCCGTTCCGCATCGT
```

How would you do this using brute force? You shouldn't, but how would you approach it?

Can you see the overlapping subproblems? 

Let's say you have two strings:
```
"a_1 a_2 a_3 ... a_m" and "b_1 b_2 b_3 ... b_n"
```
You have two possibilities here: either `a_1` matches `b_1`, or they don't: 

- if `a_1` matches `b_1` then your longest common substring should contain `a_1` == `b_1`, you can then
  compare `"a_2 a_3 ... a_m:` to `"b_2 b_3 ... b_n"`
- if they do not match, then you have two more options: 
    - compare `"a_2 a_3 ... a_m"` to `"b_1 b_2 b_3 ... b_n"`, or
    - compare `"a_1 a_2 a_3 ... a_m"` to `"b_2 b_3 ... b_n"`

Now, when comparing `"a_2 a_3 ... a_m"` to `"b_1 b_2 b_3 ... b_n"`, what if `a_2` do not match `b_1`? You have
two more options. Do you see an overlapping subproblem? How do you avoid computing the subproblems again and again?

If you come to class, then you would have seen me presenting this in a diagram that makes it very obvious, 
and then showing how the diagram is basically a 2D array. I hope you remember this bit. 

The actual algorithm is very easy, and I will demonstrate this in class. The important part is for you to appreciate the dynamic programming aspect of this problem.

Reference: https://www.geeksforgeeks.org/longest-common-subsequence/

### Longest (Strictly) Increasing Subsequence

This is marked as a hard question in Week 3 notes (Q13), but I actually think it's not that bad. In fact, 
if you take the special case where all integers are unique, you can use the LCSS algorithm above (can 
you see how?). To make this simpler, I will also limit it to strictly increasing subsequence.

Given a sequence of integers, say, `[2, 4, 3, 5, 3, 7]`, what is the longest strictly increasing subsequence?

As in the previous questions, first question I like to ask is: how would you do this using brute force?
How did you do it in your head?

What about the LIS in 
```
[8,10,19,12,17,15,10,6,7,9,14,6,1,6,1,4,4,6,20,10,9,4,17,9,2,11,18,12,20,11]
```

Ok, let's go back to `A = [2,4,3,5,3,7]`. What we need is a look-up table L, where
```
L[i] = the longest strictly increasing subsequence ending at A[i]
```
You can compute this naively, e.g.:

- to compute L[5], you need to compute L[4], L[3], L[2], L[1], L[0],
- to compute L[4], you need to compute L[0]
- to compute L[3], you need to compute L[2], L[1], L[0]

See the overlapping subproblems just like in the fibonacci case? Can you use the same approach to make
it more efficient? 

Yep, work from the left.

All you need is
```
for(int i = 1; i < L.length; i++){
  for(int j = 0; j < i; j++){
    if(arr[j] < arr[i] && L[i] < L[j]+1){
      L[i] = L[j]+1;
    }
  }
}
```
```
L[0] = 1, L[1] = 2, L[2] = 2, L[3] = 3, L[4] = 2, L[5] = 4
```
The complexity of this algorithm is O(n^2). Can you see why?

Reference: https://www.geeksforgeeks.org/longest-increasing-subsequence/

Note that there is a O(n log n) method to do this as well!

### Coin Row Problem

This is Question 14 from the Week 3 Notes.

Another hard problem, and this time I think it is actually hard. I don't have the time to write notes for this, because I don't plan to discuss it in class, but the reference in geeks for geeks is very good:

https://www.geeksforgeeks.org/dynamic-programming-set-31-optimal-strategy-for-a-game/

I don't expect the average 2nd year student to be able to solve this problem (or even understand the code), so don't worry too much if you don't understand it. However, I do expect you to be able to understand the problem 
and see the overlapping subproblems. 

<!---
self note:

10  5 20  9  1  8

10 10 25 30 24      10
    5 20 14 21 22    5
      20 20 21 28   20
          9  9 10    9
             1  8    1
                8    8

how to get 30? well, this scenario is for 10 5 20 9, you can either take 10 or 9. If you take 10, then you look 
at the scenario 5 20 9, if you take 9, you look at the scenario 10 5 20

so max( 10 + min(20,20), 9 + min(10,20) ) 
-->


 