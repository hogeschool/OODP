Revision
--------------------
- What is recursion?
    > Recursion is the process of defining a problem (or the solution to a problem) in terms of (a simpler version of) itself. In programming terms it is when a method calls itself (either directly or indirectly) in order to solve a problem.
- What is a base case?
    > The base case in recursion is the condition that stops the recursion. It's a simple, non-recursive scenario that can be solved directly, preventing the method from calling itself indefinitely. 
- What is a recursive call?
    > A recursive call is the actual invocation of the function within itself. It's the point in the function where it calls itself to solve a smaller part of the problem. 
- Can all recursive programs be written iteratively?
    > Yes, all recursive programs can be rewritten iteratively. This often involves using a stack data structure to simulate the function call stack that recursion uses. However, the iterative version might be more complex and less intuitive than the recursive one.
- Can all iterative programs be written recursively?
    > Yes, all iterative programs can be written recursively. However, this might not always be practical or efficient. Recursive solutions can sometimes lead to excessive memory usage and stack overflow errors if the recursion depth is too high.
- When is recursion useful?
    > Recursion is particularly useful for problems that can be broken down into smaller, similar subproblems. They are also very useful when working with nested structures (e.g., directories, linked lists)
- What problems might you run into when using recursion? 
    > You may run out of room on the stack and cause a stack overflow exception
- What does the following code do? What value would be returned by Mystery(5)
    ```
        public static int Mystery(int n)
        {
            return n <= 1 ? 1 : n * Mystery(n - 1);
        } 
    ```

 