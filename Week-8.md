The topic this week is on Priority Queue (Heaps). There is quite a lot of practical coding elements this week, so you should try coding them. The most important questions are Q1, Q3, Q5, Q9, and then maybe Q2. Let's see how much we can go through.

Generally, I am not going to post code solutions on my GitHub because you should attempt these yourself.
However, Q9 is about reading text from a file, which you probably have not done before, and since this is going to be important for your second assignment, I'm going to put parts of the code here (as well as explaining it). The full code should be on my GitHub soon. 

## Reading a text file
The first method is based on [BufferedReader class](https://docs.oracle.com/javase/8/docs/api/java/io/BufferedReader.html), and this is the method that Mark used in his example.
```
try(BufferedReader reader = Files.newBufferedReader(Paths.get("src/books.txt")))
{
  String line;
  String[] elements;
  while( (line=reader.readLine() ) != null){
    elements = line.split(",");
    booklist.add(new Book(elements[0], Double.parseDouble(elements[1])));
  }
}
catch(IOException e){
  System.out.println("exception: " + e);
}
```

## Exception

In the above code, some of you may have seen a `try-catch` block for the first time in your life. a `try-catch` block is used to handle **exceptions**, another term that you may not have heard before. It is not necessary for you to understand what exception is in 225. For 225, the reason you need to use `try` keyword is because the code won't compile otherwise, and that should be reason enough to use `try`. 

There are resources online if you are interested:

https://beginnersbook.com/2013/04/java-exception-handling/
https://beginnersbook.com/2013/04/try-catch-in-java/



