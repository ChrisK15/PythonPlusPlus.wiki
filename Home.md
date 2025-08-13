Welcome to the PythonPlusPlus wiki!

> _Why this language, and why this language design?_

The following language was created to improve my knowledge and experience of OOP in Python. This language is intended to solve basic OOP problems, and could be a good tool to teach those who are unfamiliar with OOP the basic principles and structures. Realistically, this language is capable of creating:

* Basic object hierarchies
* Arithmetic and formulas
* Variable declaration

The languages syntax was crafted with respect to Python and Java/C++. Variables must be given a value at initialization. Blocks and semicolons were implemented to keep the tokenizing and parsing process simple for development.

> _Code snippets highlighting features, edge cases, and known limitations, along with relevant explanations_

Basic OOP example that showcases class declaration, inheritance, and constructor features:
```
class Animal {
    init() {}
    def void speak() { return println(0); }
}

class Cat extends Animal {
    init() { super(); }
    def void speak() { return println(1); }
}

class Dog extends Animal {
    init() { super(); }
    def void speak() { return println(2); }
}

Animal cat = new Cat();
Animal dog = new Dog();
cat.speak();
dog.speak();
```

[Fizz Buzz](https://leetcode.com/problems/fizz-buzz/description/) in PythonPlusPlus, which showcases how this language is limited by the design decisions that we're made. No functions outside of classes, missing some arithmetic and math operations(%, .floor(), etc.), no recursion.
```
class Solution {
    init() {}
    def void fizzbuzz(int i) {
        int x = i / 3;
        int floor_result = 0;
        while (x >= 1) {
            x = x - 1;
            floor_result = floor_result + 1;
        }
        int mod_result = i - (floor_result * 3);
        if (mod_result == 0) {
            x = i / 5;
            floor_result = 0;
            while (x >= 1) {
                x = x - 1;
                floor_result = floor_result + 1;
        }
        mod_result = i - (floor_result * 5);
        if (mod_result == 0) {
            return println(10);
        }
        }

        x = i / 3;
        floor_result = 0;
        while (x >= 1) {
            x = x - 1;
            floor_result = floor_result + 1;
        }
        mod_result = i - (floor_result * 3);
        if (mod_result == 0) {
            return println(1);
        }

        x = i / 5;
        floor_result = 0;
        while (x >= 1) {
            x = x - 1;
            floor_result = floor_result + 1;
        }
        mod_result = i - (floor_result * 5);
        if (mod_result == 0) {
            return println(0);
        }
    }
}

solution = new Solution();
solution.fizzbuzz(15);
```

> _Knowing what you know now, what would you do differently?_
* I would definitely make the language more rich with basic programming features such as function declarations and more arithmetic operators.
* Test-driven development would be more heavily emphasized, this strategy was not fully utilized till I started the parser.

> _How do I compile and run your compiler?_
```shell
# Make sure you are running Python3.13!

# Clone the repository
https://github.com/ChrisK15/PythonPlusPlus.git

# Navigate to project directory
cd PythonPlusPlus

# Install Poetry
curl -sSL https://install.python-poetry.org | python3 -

# Install CLI commands and dependancies
poetry install

# Run test files (and create your own)
ppp test_files/test.pp
```

> _Formal syntax definition_
```
- type ::= `int` | `boolean` | `void` | Built-in types classname class type; includes Object and String 
- comma_exp ::= [exp (`,` exp)*]
- primary_exp ::= 
    - `var` | `int` | Variables, strings, and integers are expressions
    - `(` exp `)` | Parenthesized expressions
    - `this` | Refers to my instance
    - `true` | `false` | Booleans
    - `println` `(` exp `)` | Prints something to the terminal
    - `new` classname `(` comma_exp `)` | Creates a new object
- call_exp ::= primary_exp (`.` methodname `(` comma_exp `)`)*
- mult_exp ::= call_exp ((`*` | `/`) call_exp)*
- add_exp ::= mult_exp ((`+` | `-`) mult_exp)*
- compare_exp ::= add_exp (('<' | '<=' | '>' | '>=') add_exp)*
- equality_exp ::= compare_exp (('==' | '!=') compare_exp)*
- exp ::= equality_exp
- vardec ::= type var `=` exp
- stmt ::= 
  - exp `;` | Expression statements
  - vardec `;` | Variable declaration
  - var `=` exp `;` | Assignment
  - `while` `(` exp `)` stmt | while loops
  - `break` `;` | break
  - `return` [exp] `;` | return, possibly void
  - `if` `(` exp `)` stmt [`else` stmt ] | if with optional else
  - `{` stmt* `}` | Block
- comma_params ::= [param (`,` param)*]
- param ::= type var
- methoddef ::= `def` type methodname `(` comma_params `)` `{` stmt* `}`
- constructor ::= `init` `(` comma_params `)` `{` [`super` `(` comma_exp `)` `;` ] stmt* `}`
- classdef ::= `class` classname [`extends` classname] `{` (param `;`)* constructor methoddef* `}`
- program ::= classdef* stmt+ | stmt+ is the entry point
```