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
* true at the end of one iteration of the loop if it is true at the start of the loop (i.e. maintained)

The third condition



### Sample Problem 2

5 7 12 8 5 8 9 11 13 18
 2 5 -4 -3 