
## AimQL
Query language for searching runs

### Literals
Literal is a raw data given in a variable.

#### Numeric Literals
Numeric literals can belong to 2 different numerical types: `Integer`, `Float`.

#### String literals
A string literal is a sequence of characters, which can be surrounded by double quotes.

#### Boolean literals
A Boolean literal can have any of the two values: `True` or `False`.

#### Special literals
AimQL contains one special literal i.e. `None`.

#### Literal Collections
There are two different literal collections: `List` literals(`[member, member]`) and `Tuple` literals(`(member, member)`).

### Operators
Operators are special symbols that carry out logical computation. The value that the operator operates on is called the operand.

#### Comparison(relational) operators
Comparison operators are used to compare values. It returns either True or False according to the condition.

| Operator   | Meaning                         | Example                                                   |
| -----------| ------------------------------- | --------------------------------------------------------- |
| `>`        | Greater than - True if left operand is greater than the right | x > y |
| `<`        | Less than - True if left operand is less than the right | x < y |
| `==`       | Equal to - True if both operands are equal | x == y |
| `!=`       | Not equal to - True if operands are not equal | x != y |
| `>=`       | Greater than or equal to - True if left operand is greater than or equal to the right | x >= y |
| `<=`       | Less than or equal to - True if left operand is less than or equal to the right | x <= y |

#### Logical operators
Logical operators are the `and`, `or`, `not` operators.

| Operator   | Meaning                         | Example                                                   |
| -----------| ------------------------------- | --------------------------------------------------------- |
| `and`      | True if both the operands are true | x and y |
| `or`       | True if either of the operands is true | y or y |
| `not`      | True if operand is false (complements the operand) | not x |

### Identifiers
An identifier is a name given to variables.

### Expressions

#### Atoms
Atoms are the most basic elements of expressions. The simplest atoms are identifiers or literals.

#### Primaries
Primaries represent the most tightly bound operations of the language, like atoms or attribute references.

#### Attribute references
An attribute reference is a primary followed by a period and a name.

#### Parenthesized forms
A parenthesized form is an optional expression list enclosed in parentheses.

### Statements

#### Select statement

The Select statement is used to select metrics.
Syntax: `metric [, metric] if expression`