Functions in G+ are different than most programming languages.
With G+ you can have multiple return values.

for defining only one return
```c++
func (int) HelloWorld (int helloInt) {  
     
      helloInt = helloInt + 52;

      return helloInt;
}
```

For defining more than one return

```c++
func (int, float, std::string) HelloWorld (int helloInt, float testFloat, std::string testString) {       

      helloInt = helloInt + 52;
      testFloat = testFloat + 21;
      testString = std::string("Hello World");

      return helloInt, testFloat, testString;
}
```

***

## Breakdown

func(`Variable(s) as outputs`) `FunctionName` (`Variable(s) as input`) {}


