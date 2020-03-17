[Article referenced ](https://stackify.com/unit-testing-basics-best-practices/)

**What unit testing isn't. **

- Not all tests are unit tests. 
- Unit tests aren't just things in a database or something that reads from a disk. 
- Unit tests dont deal with their environment and with external systems. 
- Unit tests dont count as other tests. 
- Unit tests dont throw out thousands of requests for a service. 
- Unit tests dont generate random data. 
- Unit tests dont exercise multiple components of your system and how they act. 

**What is unit testing** 

- Unit tests isolate and exercise specific units of code. 
- C# think of units as a **method**
- When testing make sure to test each method individually not as a whole with every method 


**EXAMPLE OF UNIT TEST** 

`class Program`
`{`
    `static void Main(string[] args)`
    `{`
        `var calculator = new Calculator();`

        `int result = calculator.Add(5, 6);`

        `if (result != 11)`
            `throw new InvalidOperationException();`
    `}`
`}`


**Unit testing best practices**
1. Arrange, Act, Assert
- Arrange what you need to run the experiment
- invoke the add method and capture the result
-general category of action that you cannont omit and have a unit test

2. One Assert Per Test Method
- Make sure you dont bloat or over use one test. 
- using only one test isnt the best way to do this.
- more than one test isnt bad. 

3. Avoid Test Interdependence
- Each test should handle its own setup and tear down. 
- Ordering is very important. 
- tests can run in parallel 

4. Keep It Short, Sweet, and Visible
- keep tests short and sweet 
- You should see what is wrong or affected at a glance 

5. Recognize Test Setup Pain as a Smell
- Tests are a great way to figure out if your code is to complicated or messy
- If you cant add a test easy maybe re think how your code is written

6. Add Them to the Build
- If you have multiple builds and any tests fail then the build fails. 
- Take the failures as a way to slow down and review your code. 

