## Overview
C# is a **strongly-typed** language. That means that you must specify what `Type` or `Types` you are using at all times while working with values and objects.
There are many more pros than cons because of this, but that is out of the scope of this document.
Just know that because of knowing the types while coding, your IDE will be help you greatly and catch things in real-time!

Whether you are new to programming or new to C#, this document should help you with getting started after you have pulled out the code from this repo.
The goal is to give a brief, but effective explanation of basic concepts in C# while also providing supporting examples.

Each example will print something out to our "make-believe" Console/Terminal. Read over each example and try to figure out what it will print out before reading the answer below it.

## Quick Tour of Types and Variables
C# is made up of two different Types: `Value` and `Reference`. (There are more _subtypes_ under each like `enum` and `interface`).
We won't cover all of them, but we will cover the most common. You will most likely be familiar with these, so let's get right into some examples.


1. Integer (`int`)
Pretty self-explanatory, but `int` represents a 32-bit whole number.

```C#
int firstNumber = 2;
int secondNumber = 3;
int sum = firstNumber + secondNumber;

Console.WriteLine(sum);
```

Hopefully you were able to figure out `int sum = 5`! Let's break it down:
`int` - the Type of the variable
`sum` - the Name of the variable
`=` - the Assign operator (we'll cover `operators` further down)
`5` - the Value to assign the variable

```C#
var firstNumber = -2;
var secondNumber = 3;
var sum = firstNumber + secondNumber;

Console.WriteLine(sum);
```

This is a bit of trick question. The `var` keyword can be used on the as the Type on the left as long as the right side **implies** it's type.
In this case, the code will know that `firstNumber` is an `int` because `-2` _is_ an Integer! Also, `var sum = 1` :)


2. Double (`double`)
There are multiple **Floating Types**: `float`, `double`, and `decimal`. We'll quickly cover `double`, but feel free to read up on the other two as you continue your C# journey. These are great for working with decimals like percentages, money, or degrees! Technically, there is a _right_ floating type for each job, but we won't cover that here.

```C#
double subtotal = 32.75;
double tip = 5.00;
var total = subtotal + tip;

Console.WriteLine(total);
```

`total` is most definitely a `double` and its value is `37.75`!


3. Boolean (`bool`)
This is either `true` or `false`. It's that simple.

```C#
bool carlosIsHandsome = true;

if (carlosIsHandsome)
{
    Console.WriteLine("Aww. Thanks program :)");
}
else
{
    Console.WriteLine("Ouch!");
}
```

This would print "Aww. Thanks program :)". I'm now introducing you to the `if/else` statement. `if (condition)` where `condition` is a boolean. Let's read this code real quick: "If Carlos is handsome, then print 'Thanks Program". Else, print 'Ouch!'". Pretty easy right?

```C#
if (5 > 2)
{
    Console.WriteLine("5 is greater than 2!");
}
```

This time, we put an `expression` as the `if condition`. We can put anything as the condition as long as it **returns** a `bool` (true or false).


4. String (`string`)
Strings are a series of zero or more characters. Like most things, this is best with an example:

```C#
string firstName = "Carlos";
string lastName = "Kidman";
var fullName = "Carlos" + " " + "Kidman";

Console.WriteLine(fullName);
```

`fullName` is `"Carlos Kidman"`. Yes, we can add strings together like this! Also, notice how I added a `space` character between my first and last names. This is a valid string.

```C#
string str = "";

if (5 == 5)
{
    str = "equal-to operator";
}

Console.WriteLine(str);
```

`string str = "";` may seem a bit odd, but this is just an `Empty` string and is valid. You've been introduced to a new operator called the `Equal To` operator. It checks to see whether the left side is equal to the right side and then returns true or false which makes it perfect as our "if condition" and would print "equal-to operator".

```C#
string str = "";

if (5 != 5)
{
    str = "equal-to operator";
}

Console.WriteLine(str);
```

This "if condition" is the inverse. `!=` means `not equal to`. `!` is the `logical not` operator and basically means "is not". In this case, asking `if 5 is not equal to 5` would return false. That means it would print "". It would print an empty string! Feels bad man.


5. Object (`object`)
This is the `base class` of all other types. Everything in C# is ultimately an object. I won't cover it more in this document, but I want this to be something you see because it will be something that's very important. I've provided more links to read more if you'd like, but, for now, just know that everything in C# is an `object`. `int` is an object. `string` is an object. `bool` is an object. etc.


6. Class (`class`)
Classes are used to make your own custom objects! You can make as many as you want and how ever you want! Classes are the bread and butter of C# and what make it the Object-Oriented Programming (OOP) language it is. We could spend so much time on Classes, so once again, examples are king. We'll dabble enough so you can understand the gist of Classes, but please know that there is so much more to learn and I hope you are willing to ask questions, research, and practice!

```C#
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person p = new Person();
p.Name = "Carlos";
p.Age = 27;

Console.WriteLine(p.Name);
Console.WriteLine(p.Age);
```

I hope that's not too daunting to read at first. Let's break it down so we can understand what is happening.

`public` - the `Access Modifier` that says what level of protection this Type has. By default, everything in C# is `private`. Once I specify that it's `public`, that means that any code or file within my project can see and use my `Person` class.

`class` - specifying that this is a `class` Type.

`Person` - the Name of my class. Also notice how the class uses braces `{}`. Everything within those braces are part of the class.

`Person p = new Person();` - whoa. Lots of words. If we remember our examples above, then we know that `Person` is the type of the variable and `p` is the name. We are then assigning `p` a new `instance` of our `Person` class. This process is called **Instantiation**. We are creating a new instance of our Person class and assigning it to the variable on the left. (This will make a little more sense in the next example).

`p.Name = "Carlos";` and `p.Age = 27;` - in our Person class, we created two lines with that cryptic-looking `{ get; set; }`. These are called **Properties** and they are the properties of our class. If you think about it, what makes up a person? Each person has an name, an age, a height, favorite foods, etc. Each of these is a property! So in our example, we are just specifying that our Person only has a Name (which is a _string_) and an Age (which is an _int_).

After creating an instance of Person called p, we can then **set** its properties. `p.Name = "Carlos"` is setting the Name property to "Carlos". `p.Age = 27` is setting the Age property to 27. We then want to **get** the Name and Age properties to print them out. By calling `p.Name`, we are getting or returning the value that `p.Name` holds and using that value to print. There you go! That's what the `get` and `set` keywords are doing. That tells the properties that we can get the values those properties are holding, but also that we can set the values whenever we want to.

```C#
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person p1 = new Person();
p1.Name = "Carlos";
p1.Age = 27;

var p2 = new Person
{
    Name = "Karen",
    Age = 26
};

if (p1.Age > p2.Age)
{
    Console.WriteLine("Ha! You're old");
}
```

This example is two-fold: to show `object literal` syntax and to show that we can use the same Person class to instantiate as many people as we want!
For `p2`, we can use the `var` keyword because it's implied that it's a Person Type on the right. Also notice that we are using braces to instantiate the Person class and don't need to say `p2.Name = "Karen"` or `p2.Age = 26`. This is called an **object literal**. In C#, you will see syntax like this quite a bit, but I'll leave it up to you to study further.

The main point I want to illustrate is how we are now using our one Person class to create two people! Yes, they are both Person objects, but they are very different. In this case, p1.Age is greater than p2.Age, so "Ha! You're old" would be printed. Classes are super important to understand and are the bread and butter of the Page Object Model in UI Automation.


7. Collections (Array, List, Queue, etc.)
In C#, there are many types of collections and each has it's roles and uses. It's up to you to know which is the best for the job at hand, but starting out, we'll focus on the `array`. An Array is just a collection of elements of the type you specified. Doesn't sound so good that way, so as always, it's example time.

```C#
int[] numbers = { 1, 3, 4, 2, 5 };

foreach (var num in numbers)
{
    Console.WriteLine(num);
}
```

Arrays use the `[]` in front of the type you will be using. `string[]`, `double[]`, etc. will create arrays of those types, but the example above is an array of integers. Then, you'll see that the array is given a value using the braces `{}` with a comma-separated list of integers. It's that simple!

You've also now been introduced to the `foreach loop`. Let's read it: "For each integer in the numbers array, print the value". `var num` can be a little confusing here, so let's break that down a bit more.

`var` - it's implied that it's an `int` because numbers is an array of int.

`num` - the name of the variable in the current iteration of the loop. Remember, `foreach` creates a loop. Think of this in your head for a sec. You've told the code to go through each number in the array of numbers. It will start on the left and move to the right. In the first iteration of the loop, `num = 1`. In the next iteration, `num = 3`. Then on and on until it has gone through each num in numbers.


8. Null (`null`)
Null means that the Type (value or reference types) has not been given a value. You will see this often, so it's good to be familiar with it. 

```C#
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

//Person p = new Person();
p.Name = "Carlos";
p.Age = 27;

Console.WriteLine(p.Name);
Console.WriteLine(p.Age);
```

This code with throw an exception! It will say that `p has not been defined` which is bad. That means that code doesn't know what `p` is because we haven't told it anything about `p`! (Observe that the `//` "comments the code" out which means that the code ignores it and only sees it as a comment). Let's give this another try.

```C#
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person p;
p.Name = "Carlos";
p.Age = 27;

Console.WriteLine(p.Name);
Console.WriteLine(p.Age);
```

This code will throw an exception as well! It will say that `p is null` or `Object reference is not set to an instance of an object`. The code is absolutely right! We have **declared** that p is a Person type, but we haven't actually given a value. In this case, we haven't instantiated our `Person p` object yet.

```C#
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person p;

if (p == null)
{
    p = new Person();
    p.Name = "Carlos";
    p.Age = 27;
}

Console.WriteLine(p.Name);
Console.WriteLine(p.Age);
```

This code WON'T throw an exception! There may be times where you don't want to assign p a value in case it may have been given a value somewhere else and you don't want to override it. In that case, we have **declared** it by saying `Person p;`, but then we check if it's `null` with an `if statement` and assign it values if needed. In other words, we are making sure that p is not null before printing out information.


## Next Steps
We have covered the more common types that you will see in C#, but know that there is a ton more out there. There are many articles, videos, etc. that go over the different types in C# and how/when to use them, but hopefully this quick tour was enough to help you understand typing in C#.

Practice is always the best way to continue learning because it will force you to work with these concepts, but ask questions and seek out the answers to those questions.

Here is a great page from Microsoft about their Base Types and Variables: https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/types-and-variables