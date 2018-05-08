## Question 1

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

## Question 3

Please complete the `insert()` function

The code should be similar to the one above. A few things