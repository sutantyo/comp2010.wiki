## Dynamic Programming

The canonical example on why you do dynamic programming is computing the n-th fibonacci number.
Recall that in a fibonacci sequence, the n-th number is the sum of the (n-1)-th and (n-2)-th 
number, i.e.
```
1, 1, 2, 3, 5, 8, 13, 21, 34, 55
```
It is not something you do recursively, because you will be computing the same things and things again,
e.g. if f(n) = the n-th fibonacci number
```
f(7) = f(6) + f(5) = f(5) + f(4) + f(4) + f(3) = f(4) + f(3) + f(3) + f(2) + f(3) + f(2) + ...
```