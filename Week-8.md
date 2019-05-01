The topic this week is on Priority Queue (Heaps). There is quite a lot of practical coding elements this week, and you should try coding them. The most important questions are Q4, Q2, Q5, Q6, Q8, Q9 and then maybe Q10. Let's see how many we can go through.

Q4 is one you should attempt yourself and can submit for feedback. It is an important question, so please do give it a go (I'd rather not go through it in class). 

Generally, I am not going to post code solutions on my GitHub because you should attempt these yourself.
However, Q10 is about reading text from a file, which you probably have not done before, and since this is going to be important for your second assignment, I'm going to put parts of the code here (as well as explaining it). You can see the full code in my repository under Week 8. 

## Reading a text file

The first method is based on [BufferedReader class](https://docs.oracle.com/javase/9/docs/api/java/io/BufferedReader.html), and this is the method that Mark used in his example.
```java
// you need a try block here because the file may not exist (read below about exceptions)
try(BufferedReader reader = Files.newBufferedReader(Paths.get("src/books.txt")))
{
  String line;
  String[] elements;
  // read a whole line until there are none left
  while( (line=reader.readLine() ) != null){
    // the next line splits the line on the , character 
    elements = line.split(",");
    // create a new book based on the entries (read the Book class)
    booklist.add(new Book(elements[0], Double.parseDouble(elements[1])));
  }
}
// if the file is not found, what should we do?
catch(IOException e){
  System.out.println("exception: " + e);
}
```

The second option is to use the [Scanner class](https://docs.oracle.com/javase/9/docs/api/java/util/Scanner.html). BufferedReader is just a line reader, so it can only read line-by-line as a String. Scanner class is more versatile as it can read tokens. Here is the code that does the exact same thing as the BufferedReader example above.

```java
try(Scanner in = new Scanner(new File("src/books.txt")))
{
  String[] elements;
  // hasNext() check if there are still any tokens left
  while(in.hasNext()){
    // grab the nextLine and split on ,
    elements = in.nextLine().split(",");
    booklist.add(new Book(elements[0], Double.parseDouble(elements[1])));
  }
}
catch(IOException e){
  System.out.println("exception: " + e);
}
```

The biggest difference between BufferedReader an Scanner is that Scanner is a parser, meaning that it can read in more than just lines, for example, if there is a line with 2 integers, a double and a string, e.g:
```
104 15 200.24 Hello
```
then you can set Scanner to put them into different variables, e.g.:
```
int a = in.nextInt();
int b = in.nextInt();
double c = in.nextDouble();
String s = in.next();
```

## Exceptions

In the above code, some of you may have seen a `try-catch` block for the first time in your life. A `try-catch` block is used to handle **exceptions**, another term that you may not have heard before. It is not necessary for you to understand what exceptions are in 225. For 225, the reason you need to use `try` keyword is because the code won't compile otherwise, and that should be reason enough to use `try`. 

However, it's not a difficult concept, and there are plenty of resources online if you are interested, e.g:

https://beginnersbook.com/2013/04/java-exception-handling/
https://beginnersbook.com/2013/04/try-catch-in-java/

In short, exceptions are mistakes in the code that cannot be checked until runtime. The compiler will try to detect your code and let you know if the are mistakes, e.g. if you misspelled something or use the wrong type. Unfortunately the compiler cannot predict that a user will ask for array position 100 when there is only 10 elements in the array. However, it can predict that such error may occur. 

If an error occurs during runtime, a Java program will throw an exception and stop rather than continuing to run the program (with unknown consequences). 
You have seen several exceptions yourself (e.g. array out-of-bound exception and null pointer exception). 
So in the above example, Java can predict that something wrong will happen if the file name supplied is not found, and it forces you to handle that error. It's just good programming practice.

I hope that makes enough sense, but really, it's not part of 225 (you will see this more in 229). 

## Comparator 

I don't have time yet to complete the notes, so I will add more later.

For a more complete reference, you can check https://www.geeksforgeeks.org/comparable-vs-comparator-in-java/

When you create a new Java class, you do not generally have a way to compare different Objects of that class. For built-in types like int, double, etc, you can use the logical operator (<, >, ==), but for user-defined types (i.e. classes), you have to implement something yourself, e.g. compareTo, which you have written in Comp125. 

You need to be able to compare user-defined types so that you can leverage many of Java's built-in classes that needs object comparison. The most important one for this week is the PriorityQueue class (how else can you know which one has the highest priority?). Another useful one to use is Collections.sort(). 

The method that Mark suggest you use is to create a Comparator class. Here is an example:

```
import java.util.Comparator;

public class BookSorter implements Comparator<Book>{	

  public int compare(Book b1, Book b2){
    return b1.getName().compareTo(b2.getName());
  }
}
```


##  Question 2

```java
int pqsize = pq.size();
if (pqsize % 2 == 1){
  for (int i = 0; i < pqsize/2; i++){
    pq.poll();
  }
  System.out.println(pq.peek());
}
else{
  for (int i = 0; i < pqsize/2-1; i++)
    pq.poll();
  float median = pq.poll();
  median = (median + pq.poll())/2;
  System.out.println(median);
}
```