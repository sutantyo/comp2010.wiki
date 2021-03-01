## Introduction

I like to think that there are two major running themes this unit: **complexity** and **correctness**. Complexity is about
how efficient your program is. Correctness is about whether or not your program returns the correct result (how do you
know this anyway?). 

We measure the performance of an algorithm using the big-O notation, which is something you have encountered (briefly?) in
COMP1010. At this point hopefully you are familiar with the following classes: `O(n)`, `O(n^2)`, and `O(log n)`. 
We can discuss a bit about them, and also why it's a fair way to measure code performance.

As for correctness, how do you tell if your program is correct? In COMP1010 you know this from unit testing, i.e. you try
a bunch of inputs and then see if the output matches. However, obviously this is limited because it is impossible to test
every possible input (there would be an infinite combination in most cases). One way you will do this in COMP2010 is by the
use of loop invariants. 

## Loop invariants

What are loop invariants? Don't worry too much about the 'loop' bit; let's just think about the word invariant for now. 
Invariant are something that does not change (does not vary). How are they useful? Let's take a very simple approach.

Suppose that you are flying a plane, and for simplicity sake, let's say that you're already airborne and currently travelling 
at a certain speed. Suppose that you want to get to Point X, which is 2400 kilometres away (on a straight line). 
You want to arrive in 4 hours or less. What do you have to do to ensure that you accomplish this (actually, I can think of 
two things that you have to do). 

Let's think about another problem. Suppose that you have a list of people and their phone numbers, 
and you need to know how many people have had their covid vaccinations.
How would you do this? How do you know that you have the right answer in the end? Now, let's imagine that you are
a contact tracer (and to make it simple, let's say we can immediately detect if a person has been infected
by the virus). How do you determine how many people have been infected by the virus?

In the above examples, there is a certain 'truth' that you cling on to, because as long as you can maintain that condition, then you
can (mathematically) convince yourself that you have done what you set out to do. Whether that's maintaining a certain speed,
remembering the count, or noting how the virus can propagate, you use these to argue that what you're doing is correct.

A loop invariant is just a formalised version of this notion, specifically used to show that a loop is correct. To be more formal,
a loop invariant is a statement that is:
* true at the initialisation of the loop
* true at the end of one iteration of the loop if it is true at the start of the loop (i.e. the correctness is maintained)

The third condition is that, if it's also true at the end, then the termination condition (i.e. what makes the loop stop) is going
to tell you that the loop is correctly performing its task.

Let's say you want to write a loop that counts the number of negative integers in an array. Suppose that you use the variable `count` 
to record the number of negative integers you have encountered so far
A statement that satisfies the above condition is:
```
count is the number of negative integers in A[0 .. i-1]
```
where `A` is the array that you are traversing. 

Some other problems we can discuss:
* find the maximum element in an array
* insertion sort / selection sort
* VLSI chip problem

## Complexity

We're going to discuss one problem: given a room with `n` people, determine if there are two people with the same birthday.

Here is a list of complexity classes that you're going to see in this unit, and also a small example for each:
* `O(log n)` - binary search
* `O(n)` - linear search, bucket sort
* `O(n^2)` - pairwise comparison
* `O(n log n)` - merge sort, quicksort

You should also know about `O(1)` and `O(2^n)` (exponential) and `O(n!)`.


## Kadane Algorithm

If there is time, I will also like to go through a cool and simple algorithm called the Kadane algorithm. 

```java
import java.util.*;

public class Kadane {

  public static void main(String args[]) {
		
    Random rgen = new Random(2);
    int N = 30_000;

    ArrayList<Integer> values = new ArrayList<Integer>();
		
    for(int i = 0; i < N; i++) {
      values.add(rgen.nextInt(1_000_000));
    }
    ArrayList<Integer> differences = new ArrayList<Integer>();
    differences.add(0);
    for(int i = 1; i < N; i++) {
      differences.add(values.get(i) - values.get(i-1));
    }
	
    System.out.println(values);
    System.out.println(differences);

    long start = System.currentTimeMillis();
    System.out.println(kadane(differences));
    long end = System.currentTimeMillis();
    System.out.println("Kadane: " + (end-start) + "ms");
		
    start = System.currentTimeMillis();
    System.out.println(brute_force(values));
    end = System.currentTimeMillis();
    System.out.println("Brute: " + (end-start) + "ms");
  }

  public static int brute_force(ArrayList<Integer> values) {
	
    int max_diff = 0;
    for(int i = 0; i < values.size(); i++) {
      for(int j = i+1; j < values.size(); j++) {
	if (values.get(j) - values.get(i) > max_diff) {
	  max_diff = values.get(j) - values.get(i);
	}
      }
    }
    return max_diff;
  }
	
  public static int kadane(ArrayList<Integer> diff) {
    int max_diff = 0;
    int current = 0;
    for(int i = 1; i < diff.size(); i++) {
      current = Math.max(0, current+diff.get(i));
      max_diff = Math.max(max_diff,current);
    }
    return max_diff;	
  }
}
```