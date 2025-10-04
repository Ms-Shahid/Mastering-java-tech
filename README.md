# Mastering-java-tech

Learning Objectives - Variables
- Understand the rules of naming a variable
- Assign/overwrite a value to a variable
- Understand four basic data types: strings, boolean, ints, and floats


### Understand the rules of naming a variable

What is a Variable?
In computer science, we often need to use data. Variables are used to store a value.
Each variable in Java has:
a data type
a name
a value
We will discuss each of these parts over the rest of this reading assignment.
Three actions for variables
There are a few different actions taken involving variables:
declaring - when you set or declare the data type and name of the variable. These two pieces of a variable do not change.
assigning - when you set the value of the variable. The value of a variable can change.
accessing - when you retrieve the value of the variable by calling it’s name.

```
public class PlaygroundVariables1 {
  public static void main(String args[]) {
    
    //Declaring and assigning
    //data_type name = value;
    int number = 99;
    boolean true_or_false = true;
    String word = "testing";
    
    //accessing
    System.out.println(number);
    System.out.println(true_or_false);
    System.out.println(word);
    
  }
}
```

Data Types - Integers
Integers
Integers (often called ints) are whole numbers. They can be positive or negative. Do not use a comma when typing large numbers

```
public class PlaygroundVariables2 {
  public static void main(String args[]) {
    //add code below this line
    int number = 5000;
    System.out.println(number);
    
    
    //add code above this line
  }
}
```

Data Types - Floating Point Numbers
Floating Point numbers
Floating point numbers (often called floats) are numbers with a decimal. They can be positive or negative.

```
public class PlaygroundVariables3 {
  public static void main(String args[]) {
    //add code below this line
    double fraction = 0.001;
    System.out.println(fraction);
    
    
    //add code above this line
  }
}
```

Data Types - Boolean
Boolean
Boolean values mean true or false. You will see how boolean values are used when we talk about conditionals and while loops.

```
public class PlaygroundVariables4 {
  public static void main(String args[]) {
    //add code below this line
    boolean thisIsFun = true;
    System.out.println(thisIsFun);
    
    
    
    //add code above this line
  }
}
```

Data Types - Strings
Strings
A string is a collection of text, numbers, or symbols. Strings are always surrounded by quotation marks.

```
public class PlaygroundVariables5 {
  public static void main(String args[]) {
    //add code below this line
    String words = "This is a string";
    System.out.println(words);
    
    
    //add code above this line
  }
}
```

Declaring Variables
Declaring a Variable
Declaring a variable has two parts - setting or declaring the data type and the name of the variable. These two pieces of a variable do not change.
To declare a variable, type the data type and name of the variable you want to create, and ; (semi-colon).

```
public class PlaygroundVariables6 {
  public static void main(String args[]) {
    //add code below this line
    String my_variable;
    //add code above this line
  }
}
```
Variable Naming Rules
Here are the rules for naming a variable.

| Rule                                             | Correct                              | Incorrect                |
|--------------------------------------------------|--------------------------------------|--------------------------|
| Start with a letter, dollar sign or underscore   | `variable`, `$variable`, `_variable` | `1variable`              |
| Remainder of variable name is letters, numbers, or underscores | `var_i_able`, `var1able`            | `var-i-able`, `var!able` |
| Cannot use a Java keyword                        | `my_class`                           | `class`                  |
| Variables are case sensitive                     | `variable`, `Variable`, `VARIABLE`   | –                        |


Initializing, Assigning, and Accessing
Initializing Assigning Values
We call the process of setting the initial value of a variable initialization. You can do this separately after the declaration or combine it into the same statement as the declaration.

![alt text](image.png)

Accessing Variables
Enter the code below and see the results of the println commands. Use the code visualizer to see how the value of my_variable changes.

```
public class PlaygroundVariables7 {
  public static void main(String args[]) {
    //add code below this line
    
    String my_variable = "Hello world";
    System.out.println(my_variable);
    my_variable = "Goodbye world";
    System.out.println(my_variable);
    
    //add code above this line
  }
}
```

Lab 1: Printing
```
public class Lab_Printing {
  public static void main(String args[]) {
    //add code below this line
    String my_variable = "I am learning";
    System.out.println(my_variable);
    my_variable = " to program";
    System.out.println(my_variable);
    my_variable = " in java ";
    System.out.println(my_variable);
    my_variable = "Hooray!";
    System.out.println(my_variable);

    
    //add code above this line
  }
}
```

Lab 2: Variables

```
public class Lab_Variables {
  public static void main(String args[]) {
    //add code below this line
    String english = "Hello";
String spanish = "Hola";
String italian = "Ciao";
String french = "Bonjour";

spanish = english;
italian = spanish;
french = italian;

System.out.print(french);

    
    //add code above this line
  }
}
```

Fundamentals Challenge

Your output should look something like this:

`Hello! Today is Wednesday, May 4.
The current wait time is 4 minutes.`

```
public class Lab_Challenge {
  public static void main(String args[]) {
    
    String greeting = args[0];
    String dayOfWeek = args[1];
    String month = args[2];
    int day = Integer.parseInt(args[3]);
    int currentWaitMinutes = Integer.parseInt(args[4]);
    
    //add code below this line
    System.out.println(greeting + " Today is " + dayOfWeek + ", " + month + " " + day + ".");
    System.out.println("The current wait time is " + currentWaitMinutes + " minutes." );

    //add code above this line
  }
}
```

Exercise 1

Write a program that:

- Declares a boolean variable called my_boolean
- Initializes it to the boolean value of true
- Prints the value of my_boolean.
- Re-assigns my_boolean to the value of test
- Prints the value of my_boolean.

```
public class Exercise1 {
  public static void main(String args[]) {
    
    boolean test = Boolean.parseBoolean(args[0]);
    
    //add code below this line
    boolean my_boolean = true;
    System.out.println(my_boolean);

    my_boolean = test;
    System.out.println(my_boolean);
    
    //add code above this line
  }
}
```

Exercise 2

Write a program that:

- Declares an int variable called my_int
- Initializes it to the value of first_num
- Prints the value of my_int.
- Re-assigns it to the value of second_num
- Prints the value of my_int.
- Re-assigns it to the value of third_num
- Prints the value of my_int

```
public class Exercise2 {
  public static void main(String args[]) {
    
    int first_num = Integer.parseInt(args[0]);
    int second_num = Integer.parseInt(args[1]);
    int third_num = Integer.parseInt(args[2]);
    
    //add code below this line
    int my_int = first_num;
    System.out.println(my_int);

    my_int = second_num;
    System.out.println(my_int);

    my_int = third_num;
    System.out.println(my_int);
  }
}
```

Exercise 3

Write a program that:

- Prints the value of line1.
- On a new line, prints the value of line2.
- Make sure there is a new line after line2.

```
public class Exercise3 {
  public static void main(String args[]) {
    
    String line1 = args[0];
    String line2 = args[1];
    
    //add code below this line
    System.out.println(line1);
    System.out.println(line2);
    System.out.println();

    
    //add code above this line
  }
}
```

Exercise 4

Write a program that:

- Declares a double variable called my_double
- Initializes my_double to the value of zero
- Prints the value of my_double
- Re-assigns my_double to the value of one
- Prints the value of my_double

```
public class Exercise4 {
  public static void main(String args[]) {
    
    double one = Double.parseDouble(args[0]);
    
    //add code below this line
    double my_double = 0;
    System.out.println(my_double);

    my_double = 1;
    System.out.println(my_double);

    
    //add code above this line
  }
}
```


Learning Objectives - Arithmetic Operators
Recognize the symbols for arithmetic operators
Understand that strings can be concatenated
Know how to increment or decrement a variable
Understand the order of operations

1. The Addition (+) Operator
```
public class PlaygroundAddition {
  public static void main(String args[]) {
    
    //add code below this line
    
double a = 7;
int b = 3;
System.out.print(a + b);
    
    //add code above this line
  }
}
```

Incrementing Variables
Incrementing a variable means to change the value of a variable by a set amount. You will most often have a counting variable, which means you will increment by 1.

```
int a = 0;
a = a + 1;
System.out.print(a);
```


How to Read a = a + 1
The variable a appears twice on the same line of code. But each instance of a refers to something different.
How to Read a = a + 1

![alt text](image-1.png)

Incrementing is a common task for programmers. Many programming languages have developed a shorthand for a = a + 1 because of this, a++ does the same thing as a = a + 1.

```
public class PlaygroundIncrement {
  public static void main(String args[]) {
    
    //add code below this line
   int a = 0;
int b = 0;
a = a + 1;
b++;
System.out.println(a);
System.out.println(b);

    
    //add code above this line
  }
}
```

String Concatenation
```
public class PlaygroundConcatenation {
  public static void main(String args[]) {
    
    //add code below this line
    String a = "This is an ";
    String b = a + "example string";
    String c = a + b;
    System.out.println(c);
    //add code above this line
  }
}
```

2. Subtraction
```
public class PlaygroundSubtraction {
  public static void main(String args[]) {
    
    //add code below this line
    int a = 10;
    int b = 3;
    int c = a - b;
    System.out.println(c);

    
    //add code above this line
  }
}
```

The -- and -= Operators
Decrementing is the opposite of incrementing. Just like you can increment with ++, you can decrement using --.


The -- and -= Operators
Decrementing is the opposite of incrementing. Just like you can increment with ++, you can decrement using --.

```
public class PlaygroundSubtraction {
  public static void main(String args[]) {
    
    //add code below this line
    String a = "one two three";
String b = "one";
String c = a - b;
System.out.println(c);
    
    //add code above this line
  }
}
```
`error: bad operand types for binary operator '-'
String c = a - b;
             ^
  first type:  String
  second type: String`


3. Division
Division in Java is done with the / operator

```
public class PlaygroundDivision {
  public static void main(String args[]) {
    
    //add code below this line
    // double a = 25;
    // double b = 4;
    // System.out.println( a / b );

    double a = 25;
double b = 4;
a /= b;
System.out.println(a);
    

    
    //add code above this line
  }
}
```

Integer Division
Normally, you use double in Java division since the result usually involves decimals. If you use integers, the division operator returns an int. This “integer division” does not round up, nor round down. It removes the decimal value from the answer.

![alt text](image-3.png)


Type Casting
Type casting (or type conversion) is when you change the data type of a variable.

```
public class PlaygroundCasting {
  public static void main(String args[]) {
    
    //add code below this line
    int numerator = 40;
    int denominator = 25;

    System.out.println( numerator / denominator );
    System.out.println( (double) numerator / denominator );

  }
}
```

Parsing Strings

When you try to print an integer and a string added together, Java will automatically convert the integer into a string. This occurs because the system attempts to perform string concatenation. This is why the code above resulted in 53. To perform integer addition, you can convert b to an integer.

```
int a = 5;
String b = "3";
System.out.println(a + b);
```

When you try to print an integer and a string added together, Java will automatically convert the integer into a string. This occurs because the system attempts to perform string concatenation. This is why the code above resulted in 53. To perform integer addition, you can convert b to an integer.

```
int a = 5;
String b = "3";
System.out.println(a + Integer.parseInt(b));
```

4. Modulo

Modulo is the mathematical operation that performs division but returns the remainder. The modulo operator is %.
```
public class PlaygroundModulo {
  public static void main(String args[]) {
    
    //add code below this line
    int modulo = 5 % 2;
    System.out.println(modulo);
  }
}
```

5. Multiplication
Java uses the * operator for multiplication.

```
public class PlaygroundMultiply {
  public static void main(String args[]) {
    
    //add code below this line
    int a = 5;
    int b = 10;
    System.out.println(a + b );

    
    //add code above this line
  }
}
```

Order of Operations
Java uses the PEMDAS method for determining order of operations.
![alt text](image-4.png)

```
public class PlaygroundOrder {
  public static void main(String args[]) {
    
    //add code below this line
    int a = 2;
    int b = 3;
    int c = 4;
    double result = 3 * a - 2 / (b + 5) + c;
    System.out.println(result);

    
    //add code above this line
  }
}
```

Learning Objectives - Boolean Operators
Recognize the difference between = and ==
Be comfortable with evaluating boolean statements
Be comfortable with the AND and OR operators

Equal To
Java uses the == operator to determine equality. Beginners often confuse the = and the == operators. Remember, = is the assignment operator.

Not Equal To
The != operator checks to see if two values are not equal.

```
public class PlaygroundEquality {
  public static void main(String args[]) {
    
    //add code below this line
//     int a = 5;
// int b = 5;
// System.out.println(a == b);

int a = 5;
int b = 5;
System.out.println(a != b);
    

    
    //add code above this line
  }
}
```

Less Than
The < operator is used to check if one value is less than another value.

Less Than or Equal To
The <= operator is used to check if one value is less than or equal to another value.

```
public class PlaygroundLessThan {
  public static void main(String args[]) {
    
    //add code below this line
    int a = 5;
int b = 7;
System.out.println(a <= b);

    
    //add code above this line
  }
}
```

Greater Than
The > operator is used to check if one value is greater than another value.

Greater Than or Equal To
The >= operator is used to check if one value is greater than or equal to another value.

```
public class PlaygroundGreaterThan {
  public static void main(String args[]) {
    
    //add code below this line
    int a = 9;
int b = 17;
System.out.println(a >= b);

    
    //add code above this line
  }
}
```


And
The && Operator
The && operator allows for compound (more than one) boolean expressions. All boolean expressions must be true in order for the whole thing to be true. If only one boolean expressions is false, then the whole thing is false.


Multiple && Statements
You can chain several && statements together. They are evaluated in a left-to-right manner.

```
public class PlaygroundAnd {
  public static void main(String args[]) {
    
    //add code below this line
//     boolean a = true;
// boolean b = true;
// boolean c = false;
// System.out.println(a && b);
    

boolean a = true;
boolean b = true;
boolean c = false;
System.out.println(a && b && c);
    
    //add code above this line
  }
}
```


The || Operator
The || operator allows for compound (more than one) boolean expressions. If only one boolean expressions is true, then the whole thing is true. To be false, all boolean expressions must be false.


Multiple || Statements
You can chain several || statements together. They are evaluated in a left-to-right manner.

```
public class PlaygroundOr {
  public static void main(String args[]) {
    
    //add code below this line
//     boolean a = true;
// boolean b = true;
// boolean c = false;
// boolean d = false;
// System.out.println(a || b);

boolean a = true;
boolean b = true;
boolean c = false;
System.out.println(a || b || c);

    
    //add code above this line
  }
}
```

Not
The ! Operator
The ! operator produces the opposite of the boolean expression that it modifies.

```
public class PlaygroundNot {
  public static void main(String args[]) {
    
    //add code below this line
    System.out.println(! true);

    
    //add code above this line
  }
}
```

Short Circuiting
If Java can determine the result of a boolean expression before evaluating the entire thing, it will stop and return the value.

![alt text](image-5.png)
```
public class PlaygroundShortCircuiting {
  public static void main(String args[]) {
    //add code below this line
    System.out.println( false && 
/*Java never reaches this line*/ true); 

System.out.println( true  || 
/*Java never reaches this line*/ false); 

    
    //add code above this line


  }
}
```


Lab 1: Arithmetic Operators
Arithmetic operations in Java are mostly the same as what you learned in math class. However, the symbols used in Java can be different.

| Operation      | Symbol | Notes                                     |
|----------------|--------|-------------------------------------------|
| Addition       | `+`    |                                           |
| Subtraction    | `-`    |                                           |
| Multiplication | `*`    |                                           |
| Division       | `/`    | Always returns a float                    |
| Modulo         | `%`    | Returns the remainder after division is performed |



2: Strings
You can use the + and * operators with strings, even though the result is not based on math. Using the + operator with strings is called concatenation.
Use the text editor open in the left pane, and enter the following code:

```
public class LabStrings {
  public static void main(String args[]) {
    
    //add code below this line
    String string_1 = "hip ";
String string_2 = string_1 + string_1;
String string_3 = "hoo";
String string_4 = "ray!";
String string_5 = string_3 + string_4;
System.out.print(string_2);
System.out.println(string_5);
    

    
    //add code above this line
  }
}
```

Boolean Operators
Boolean operators are those operators which will return either true or false.

| Operation                | Symbol | Notes                                                                 |
|---------------------------|--------|----------------------------------------------------------------------|
| Equal to                  | `==`   | The `=` operator is assignment operator, not the equality operator   |
| Not equal to              | `!=`   |                                                                      |
| Less than                 | `<`    |                                                                      |
| Less than or equal to     | `<=`   |                                                                      |
| Greater than              | `>`    |                                                                      |
| Greater than or equal to  | `>=`   |                                                                      |
| And                       | `&&`   | Compares two boolean expressions. Both must be true for the whole to be true. Everything else is false. |
| Or                        | `||`   | Compares two boolean expressions. Both must be false for the whole to be false. Everything else is true. |
| Not                       | `!`    | Returns the opposite of a boolean expression.                        |


Operators Challenge
Write a boolean expression that incorporates one of the equality operators, one of the less than operators, one of the greater than operators, and two of the logical operators. The result of your boolean expression must be false.

```
public class LabChallenge {
  public static void main(String args[]) {
    
    //add code below this line
    
    System.out.println((5 > 7) && (false || 1 > 9) || 4 != 5 && ! (2 <= 3));
    
    //add code above this line
  }
}
```

Learning Objectives - If Statement
Describe if statement syntax
Use a conditional statement to make decisions
Use two or more boolean expressions in a if statement
Identify when to use compound conditionals and when not to use them

If Statement Syntax
Conditionals are pieces of code that make a decision about what the program is going to do next. The most common conditional is the if statement.

![alt text](image-6.png)

```
public class PlaygroundIfSyntax {
  public static void main(String args[]) {
    
    //add code below this line
    if(5 > 4) {
  System.out.println("1st command if true");
  System.out.println("2nd command if true");
}   
System.out.println("I will always print!"); 
    
    
    //add code above this line
  }
}
```

If Statement
If statements test to see if a certain condition is true. If yes, then a specific commands are run. The simple if statement does not do anything if the boolean expression is false.

```
public class PlaygroundIf {
  public static void main(String args[]) {
    
    //add code below this line
    if (7 != 10){
    System.out.println("The above statement is true");
    System.out.println("The above statement is still true");
}
System.out.println("This is not related to the if statement");
    

    
    //add code above this line
  }
}
```

Testing Multiple Cases
You will find yourself needing to test the same variable multiple times. Be sure that you set up your conditionals to test all possible values of the variable.

```
public class PlaygroundIf {
  public static void main(String args[]) {
    
    //add code below this line
   int grade = 90;

if(grade > 70) {
    System.out.println("Congrats, you passed the class");
}
    
if(grade < 70){
    System.out.println("Condolences, you did not pass the class");
}

    
    //add code above this line
  }
}
```

Compound Conditional Statements
Conditional statements (if statements) are used to match an action with a condition being true. For example, print Even if a number is even. If you want to test for a number being even and greater than 10, you will need two conditionals.

```
public class PlaygroundCompoundConditionals {
  public static void main(String args[]) {
    
    //add code below this line
    int num = 16;

if (num % 2 == 0 && num > 10) {
    System.out.println("Even and greater than 10");
}

    
    //add code above this line
  }
}
```

Why Use Compound Conditionals
Both code snippets below do the same thing: Ask if my_var is greater than 15 and if my_var is less than 20. If both of these are true, then Java will print the value of my_var.

![alt text](image-7.png)

The code on the left is a nested if statement - which means an if statement is inside another if statement.
The code with the compound conditional (on the right) has fewer lines of code, and is easier for a human to read. In fact, it almost reads like a sentence.


Learning Objectives - If Else Statement
Explain the difference between an if statement and an if else statement
Describe if else statement syntax

If Else Syntax
The if else statement checks to see if a condition is true, and then has specific actions that take place. But it also provides a specific set of actions if the boolean expression is false. Use the else keyword to introduce the code to run when false. Notice, else is aligned with the if keyword (no indentation) and has it’s own set of curly braces {}. You do not write another boolean expression with else.

![alt text](image-8.png)

```
public class PlaygroundIfElseSyntax {
  public static void main(String args[]) {
    
    //add code below this line
    if (5 > 4) {
    System.out.println("The boolean expression is true");
}
else {
    System.out.println("The boolean expression is false");
}

    
    //add code above this line
  }
}
```

If Else Statement
The if else statement is used when you want something to specific to happen if the boolean expression is true and if you want something else to happen if it is false.

```
public class PlaygroundIfElse {
  public static void main(String args[]) {
    
    //add code below this line
    boolean my_bool = true;

if (my_bool) {
    System.out.println("The value of my_bool is true");
}
else{
    System.out.println("The value of my_bool is false");
}
    

    
    //add code above this line
  }
}
```

Testing Multiple Cases
You will find yourself needing to test the same variable multiple times. To simplify this, you can nest if-else statements – which means you can put an if-else structure inside of another if-else structure (as shown on the right).

![alt text](image-9.png)

```
public class PlaygroundIfElse {
  public static void main(String args[]) {
    
    //add code below this line
    int grade = 62;
if(grade < 60) {
    System.out.println("F"); }
else if(grade < 70) {
    System.out.println("D"); }
else if(grade < 80) {
    System.out.println("C"); }
else if(grade < 90) {
    System.out.println("B"); }
else if(grade <= 100) {
    System.out.println("A"); }
}
    

    
    //add code above this line
}

```


Learning Objectives - Switch Case Statement
Identify when to apply switch statements instead of nested if-else
Describe the switch case syntax

Swith Case Statement Syntax
The switch case is a way to make a decision with multiple outcomes. Instead of nesting or sequencing many if statements, Java allows you to write the following:

![alt text](image-10.png)

Here are the rules for writing a switch case statement:
Start with switch followed by the variable that is going to be tested in parentheses ()
All of the cases are surrounded by curly braces {}
Each case is followed by a value (numeric or String) and a colon :
After each : write the code that should run if the variable is equal to that value
After each section of code, include break;
As the very last case, use default: and specify what should happen if none of the above cases are true


```
public class PlaygroundSwitchSyntax {
  public static void main(String args[]) {
    
    //add code below this line
    int dayOfWeek = 3;

switch(dayOfWeek) {

    case 1: System.out.print("Sunday"); //only prints if dayOfWeek == 1
                 break;
    case 2: System.out.print("Monday"); //only prints if dayOfWeek == 2
                 break;
    case 3: System.out.print("Tuesday"); //only prints if dayOfWeek == 3
                 break;
    case 4: System.out.print("Wednesday"); //only prints if dayOfWeek == 4
                 break;
    case 5: System.out.print("Thursday"); //only prints if dayOfWeek == 5
                 break;
    case 6: System.out.print("Friday"); //only prints if dayOfWeek == 6
                 break;
    case 7: System.out.print("Saturday"); //only prints if dayOfWeek == 7
                 break;
    default : System.out.print("Invalid"); //only prints if none of the above are true
    
}
    

    
    //add code above this line
  }
}
```

Switch Case vs If Else
Java allows you to use either switch case or a series of if else to handle decisions with multiple outcomes. There are a couple reasons you would use one over the other.
#1: If Else is used for ranges - Switch Case is for values
Switch case can only check for equality (i.e. num == 5) so if you need to check for a range (i.e. num > 50 && num <= 60).

![alt text](image-11.png)

```
public class PlaygroundSwitch {
  public static void main(String args[]) {
    
    //add code below this line
    int grade = 62;
int letterGrade = grade / 10;
switch(letterGrade) {
    case 10: case 9: System.out.print("A"); 
                 break;
    case 8: System.out.print("B"); 
                 break;
    case 7: System.out.print("C"); 
                 break;
    case 6: System.out.print("D"); 
                 break;
    default : System.out.print("F");
}

    
    //add code above this line
  }
}
```

#2: If Else is used for handling multiple variables
Switch case can only compare against values - not variables. For example, if you wanted to compare the inputted day of the week with the current day of the week you would need to use an if else. Switch can handle values (dayOfWeek == “Sunday”) but not variables (dayOfWeek == today).

#3: If Else is used for compound conditionals
To check multiple conditions, an if else is needed.
An example would be a multiple choice grader:

```
public class PlaygroundSwitch {
  public static void main(String args[]) {
    
    //add code below this line
    int studentAnswer = 3;
String feedback1 = "This answer is wrong because....";
String feedback2 = "This answer is correct! You know this because...";
String feedback3 = "This answer is wrong. While the first part is correct...";
String feedback;

int correctAnswer = 2;
int points = 0;

switch(studentAnswer) {
    case 1: feedback = feedback1; break;
    case 2: feedback = feedback2; break;
    case 3: feedback = feedback3; break;
    default: feedback = "Invalid answer choice";
}

System.out.println(feedback);
    
    //add code above this line
  }
}
```


Learning Objectives - For Loops
Explain for loop syntax
Identify the causes of an infinite loop
Identify the relationship between patterns, loops, and output


For Loop Syntax
```
public class ForLoops {
  public static void main(String args[]) {
    
    //add code below this line
    for(int i=0; i < 5; i++) {
    System.out.println("Hello");
}
    

    
    //add code above this line
  }
}
```


Turtle Graphics
Before continuing with loops, we are going to learn how to create graphical output with the Turtle Graphics library. Like a pencil on paper, the Turtle object leaves a line as it moves around the screen.

Turtle Syntax
The first step is to create a Turtle object to move around the screen.

`Turtle tina = new Turtle(); //creates a Turtle object called tina`

| Command            | Parameter                               | Description                 |
|--------------------|-----------------------------------------|-----------------------------|
| `tina.forward(n)`  | Where `n` represents the number of pixels | Move the turtle forward     |
| `tina.backward(n)` | Where `n` represents the number of pixels | Move the turtle backward    |
| `tina.right(d)`    | Where `d` represents the number of degrees | Turn the turtle to the right |
| `tina.left(d)`     | Where `d` represents the number of degrees | Turn the turtle to the left  |


Turtle Commands
Let’s try this very simple command below. Copy it into the text editor on your left and then click the TRY IT button to see the graphical output.
Turtle tina = new Turtle(0, 100); //change parameters to make tina visible
tina.forward(100);

What does the (0, 100) inside Turtle() do?
The (0, 100) inside Turtle() enables you to set the latitude and longitude of tina. In the example, tina starts at 0 pixel latitude and 100 pixels longitude.

| Command                | Parameter                                                      | Examples                                                           |
|-------------------------|----------------------------------------------------------------|-------------------------------------------------------------------|
| `tina.penColor("COLOR")` | Where `COLOR` represents the track or line color you want tina to leave behind | `red`, `orange`, `yellow`, `green`, `blue`, `purple`              |
| `tina.shape("SHAPE")`    | Where `SHAPE` represents the shape tina takes                  | `turtle`, `circle`, `square`, `arrow`, `triangle`                 |
| `tina.speed(s)`          | Where `s` represents how many milliseconds it takes tina to perform an action | `1` (fastest) through positive infinity (the larger the number, the slower tina moves) |


```
public class TurtleLoopImages {
  public static void main(String args[]) {
    
    Turtle tina = new Turtle(0, 100); //change parameters to make tina visible
    
    //add code below this line
    tina.shape("arrow");
  tina.speed(200);

    // for(int i = 0; i < 4; i++ ){
    //   tina.forward(75);
    //   tina.right(90);
    //   tina.forward(25);
    //   tina.right(90);
    //   tina.forward(25);
    //   tina.right(90);
    //   tina.forward(25);
    // }

    tina.speed(10);
    tina.penColor("red");

    for(int i = 0; i < 360; i++){
      tina.forward(1);
      tina.right(1);
    }

 tina.penColor("green");
  tina.shape("triangle");
  tina.speed(100);
  
  for (int i = 10; i <= 200; i+=10) {
    tina.forward(i);
    tina.right(90);
  }

    //add code above this line
  }
}
```

While Loop Syntax
while loops, like for loops, use curly braces {} and indents for all commands that should be repeated. However, for loops generally contain 3 elements (an initialized variable, a boolean expression involving that variable, and a change in the value of that variable) while a while loop usually contains just a boolean expression. The for and while loops below produce the same results.


Infinite Loops
Infinite loops are loops that do not have a test condition that causes them to stop. The following is a common mistake that results in an infinite loop:

```
int count = 5; // some random number set by user
while (count > 0) {
  System.out.println("Hello");
}
```

```
public class WhileLoopImages {
  public static void main(String args[]) {
    
    Turtle tina = new Turtle(0, 100); //change parameters to make tina visible
    
    //add code below this line
    tina.shape("arrow");
  tina.speed(200);
    int i = 0;
    while( i < 4 ){
      tina.forward(75);
      tina.right(90);
      tina.forward(25);
      tina.right(90);
      tina.forward(25);
      tina.right(90);
      tina.forward(25);
      i++;
    }



    //add code above this line

      tina.penColor("red");
  tina.shape("square");
  tina.speed(10);
  
  int i = 0;
  while (i < 360) {
    tina.forward(1);
    tina.right(1);
    i++;
  }

    tina.penColor("green");
  tina.shape("triangle");
  tina.speed(100);
  
  int i = 10;
  while (i <= 200) {
    tina.forward(i);
    tina.right(90);
    i+=10;
  }
  }
}
```


Infinite Loops Are Bad, Right?
Well, that depends. If an infinite loop is caused because the counting variable isn’t incremented, then it’s a bug. However, some programmers purposely create a condition that will always evaluate to true. Therefore, the loop will always run. In such cases, a break statement is used to stop the loop at a particular point in the program.

```
import java.util.Random;

public class BreakStatement {
  
  static Random random = new Random();
  
  public static void main(String args[]){
    
    while(true){
      System.out.println("This is an infinite loop");
      int randNum = random.nextInt(100) + 1; // random integer between 1 and 100

      if(randNum > 75){
        System.out.println("The loop has ended");
        break; // stop and exit the loop
      } // close if condition
    } // close while loop
  }
}
```

```
public class NestedLoops {
  public static void main(String args[]) {
    
    //add code below this line

    for(int i = 0; i < 5; i++ ){
      
      if( i % 2 == 0 ){
        for(int j = 0; j < 10; j++ ){
          System.out.print("<");
        }
      }else{
        for(int j = 0; j < 10; j++ ){
          System.out.print(">");
        }
        }
        System.out.println();
      }
      
      
    }
    

    
    //add code above this line
  }

```