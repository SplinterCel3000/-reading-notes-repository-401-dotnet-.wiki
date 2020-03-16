**Try Statements and Exceptions**

Example of try statement 
try
{
 ... // exception may get thrown within execution of this block
 ... // This goes through first and trys to run the execution
}
catch (ExceptionA ex)
{
 ... // handle exception of type ExceptionA
 ... // This is like a stop and evaluate the problem or to log and see what it is. 
}
catch (ExceptionB ex)
{
 ... // handle exception of type ExceptionB
}
finally
{
 ... // cleanup code
 ... // This is the end of our blocks it will clean and end the code. 
}


When you get your expectation it passes it through one of the catch blocks with the correct expectation to handle it. Once it does that it either finishes and moves past your try statement or resets and goes through another catch. Think of it as trying to do something over and over until you get the correct outcome. 

**The catch Clause** 

A catch clause specifies what type of exception to catch. This must either be System
.Exception or a subclass of System.Exception.

This will catch all possible errors so it can be very helpful in a lot of situations. 
- Program recovering regardless of specific error type. 
- You want to rethrow the exception. 
- Your error handler is the last resort before termination. 

More commonly you would use this to catch specific exception types, to avoid having to deal with things your handler wasnt meant to deal with. (its like a safety net) 

**The finally block **

This always executes. No matter what happens if an exception is thrown or if the try runs to completion this will always happen. Its used to clean up your code and move on. 

finally block executes when these occur
- catch block finishes
- after control leaves the try block because of a jump statement
- after try block ends

ONLY THING THAT CAN BEAT A FINALLY BLOCK ARE INFINITE LOOPS OR THE PROGRAM ENDING ABRUPTLY

**Using Statement** 

This statement is all about handling unmanaged resources. It provides a good way to call the Dispose and IDisposable objects within our finally block. 

Example from book 
I think this is a really nice way to clean up our code and use less lines. 

The following:
using (StreamReader reader = File.OpenText ("file.txt"))
{
 ...
}
is precisely equivalent to:
{
 StreamReader reader = File.OpenText ("file.txt");
 try
 {
 ...
 }
 finally
 {
 if (reader != null)
 ((IDisposable)reader).Dispose();
 }
}


**Common Exception types** 
(copied from the book so I can have a quick reference for future use.) 
System.ArgumentException
Thrown when a function is called with a bogus argument. This generally indi‐
cates a program bug.

System.ArgumentNullException
Subclass of ArgumentException that’s thrown when a function argument is
(unexpectedly) null.

System.ArgumentOutOfRangeException
Subclass of ArgumentException that’s thrown when a (usually numeric) argu‐
ment is too big or too small. For example, this is thrown when passing a nega‐
tive number into a function that accepts only positive values.

System.InvalidOperationException
Thrown when the state of an object is unsuitable for a method to successfully
execute, regardless of any particular argument values. Examples include read‐
ing an unopened file or getting the next element from an enumerator where
the underlying list has been modified partway through the iteration.

System.NotSupportedException
Thrown to indicate that a particular functionality is not supported. A good
example is calling the Add method on a collection for which IsReadOnly
returns true.

System.NotImplementedException
Thrown to indicate that a function has not yet been implemented.

System.ObjectDisposedException
Thrown when the object upon which the function is called has been disposed.

Another commonly encountered exception type is NullReferenceException. The
CLR throws this exception when you attempt to access a member of an object
whose value is null (indicating a bug in your code). You can throw a NullRefer
enceException directly (for testing purposes) as follows:
throw null;
