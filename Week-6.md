The exercises for this week is quite short, so feel free to get started on your assignment.

## Question 1

You are going to need recursion in most algorithms involving binary trees because you need to be able to backtrack. Whatever code you write, must work on ANY node of a binary tree. The general structure will often be something like:
```
public int function(Node node){
  if (root == null)
    return;
  else{
    return function(node.left) + function(node.right)
  }
}
```

For the coding exercises this week, take a look at the source code I uploaded (it has solutions for Q1 and Q6). 

## Question 2

A traversal is just what approach you use to traverse the whole tree. The algorithms you see in Q1 all follows a certain traversal path (mostly inorder). 
Generally, you just need to follow three simple rules:

1. In-order traversal: LEFT, me, RIGHT
2. Pre-order traversal: me, LEFT, RIGHT (or you can also do me, RIGHT, LEFT, still valid), i.e. all
   parents processed before processing their children
3. Post-order traversal: LEFT, RIGHT, me (or you can also swap), i.e. all children processed before 
   the parents are processed

The in-order traversal is: h, d, b, e, i, a, c, f, g, j, k
The pre-order traversal is: a, b, d, h, e, i, c, f, g, j, k
The post-order traversal is: h, d, i, e, b, f, j, k, g, c, a

But what about h,i,j,k,d,e,f,g,c,b,a ... is this a valid post-order traversal? Sure, why not! 
The above recipes are just guidelines on how you code a traversal easily. However, any traversal
where the children are processed before the parents is a valid post-order traversal.

## Question 3

The question should be simple enough. How do you ensure that you have a balanced Binary Search Tree?

What is the complexity of such algorithm?

## Question 4

I'm going to assume that I don't have to remove the nodes from the BST! So all you need to do is an in-order traversal.

## Question 5

How do you delete from a tree? How do you delete from a Binary Search Tree?

If the node you are trying to delete is a leaf node, then that's easy. If it has only one child,
that is still easy because you just replace that node with the child.
If the node you are trying to delete has two children, well, now we 
have to do something special.

The full description is in the lecture notes. (Will add more later)

## Question 6

The code I uploaded (see Question 1) is a solution to this approach, but it is inefficient. Why? How do we modify it so that it becomes more efficient?
