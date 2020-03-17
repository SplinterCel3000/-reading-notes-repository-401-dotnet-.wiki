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