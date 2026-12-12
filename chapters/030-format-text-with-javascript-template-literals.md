| [Previous: Store and Combine Text with JavaScript Strings](029-store-and-combine-text-with-javascript-strings.md) | [Next: Use Built-In Methods on JavaScript Strings](031-use-built-in-methods-on-javascript-strings.md) |
| --- | ---: |

# 030 - Format Text with JavaScript Template Literals

**Course section:** JavaScript strings  
**Prerequisites:** Chapters 001 to 029. You should know strings, variables, and basic expressions.  
**Core idea:** A template literal uses backticks to make strings easier to format, span multiple lines, and combine with values or expressions.

## Write a template literal

Template literals use the backtick character instead of single or double quotes.

~~~js
const message = `Hello, world!`;
console.log(message);
~~~

Template literal is also commonly called template string. The backticks are different from ordinary quote characters.

## Include quotes without escaping them

Both single and double quotes can appear inside a template literal:

~~~js
const line = `She said, "It's ready."`;
console.log(line);
~~~

This can be convenient when a message contains both quote styles.

## Insert a variable with interpolation

Place a dollar sign and braces around an expression to insert its value.

~~~js
const firstName = "Nia";
const city = "Jaipur";
const introduction = `I am ${firstName} and I live in ${city}.`;

console.log(introduction);
~~~

The expression inside ${...} is evaluated and its result becomes part of the string.

## Insert a calculation

Interpolation accepts expressions, not only variable names.

~~~js
const price = 80;
const quantity = 3;
const summary = `Total: ${price * quantity}`;

console.log(summary); // Total: 240
~~~

The calculation runs before the resulting text is produced.

## Format a value

You can call a method inside an interpolation expression:

~~~js
const amount = 18.5;
const receiptLine = `Amount due: ${amount.toFixed(2)}`;

console.log(receiptLine); // Amount due: 18.50
~~~

The toFixed method returns text with the requested number of decimal places. Number formatting is covered further in the number chapters.

## Write a string across multiple lines

Line breaks inside a template literal are included in the string:

~~~js
const instructions = `Step 1: Open the page.
Step 2: Read the message.
Step 3: Continue.`;

console.log(instructions);
~~~

The output has three lines. A regular single-quoted or double-quoted string cannot span source lines in this way without escape sequences or concatenation.

## Combine expressions and text

~~~js
const completed = 4;
const total = 6;
const progress = `Completed ${completed} of ${total} tasks.`;

console.log(progress);
~~~

Keep the expression inside the braces small and easy to read. For complex calculations, calculate a value first and then insert the variable.

~~~js
const unitPrice = 12;
const itemCount = 5;
const orderTotal = unitPrice * itemCount;
const orderMessage = `Your total is ${orderTotal}.`;
~~~

## Compare with concatenation

The same message can be built with the plus operator:

~~~js
const user = "Avi";
const oldStyle = "Welcome, " + user + "!";
const templateStyle = `Welcome, ${user}!`;
~~~

Both produce the same text. Template literals are often easier to scan when several values are inserted.

## Use a conditional expression

A small conditional expression can be placed inside interpolation:

~~~js
const isMember = true;
const status = `Membership: ${isMember ? "active" : "not active"}`;

console.log(status);
~~~

If the condition becomes complex, calculate the label separately or use an if statement before building the string.

## Preserve indentation deliberately

Every space and line break between the opening and closing backticks becomes part of the string.

~~~js
const note = `First line
Second line`;
~~~

Indenting the content in source code may also add leading spaces to each output line. Keep the template content aligned with the exact output you want.

## Common mistakes

- Using single or double quotes instead of backticks when interpolation is needed.
- Writing braces around a name without the dollar sign, which produces literal braces.
- Putting a statement such as if directly inside interpolation. Interpolation accepts expressions.
- Forgetting that line breaks and spaces inside the backticks are included.
- Making an interpolation expression so complex that the string becomes hard to read.
- Using backticks when a short ordinary string would be clearer.

## Exercises with solutions

### Exercise 1 - Personal greeting

Create a name variable and make a greeting with a template literal.

**Solution**

~~~js
const name = "Leena";
const greeting = `Hello, ${name}!`;
console.log(greeting);
~~~

### Exercise 2 - Calculate an order

Use price 15 and quantity 4 to build a message showing the total.

**Solution**

~~~js
const price = 15;
const quantity = 4;
const message = `Order total: ${price * quantity}`;
console.log(message); // Order total: 60
~~~

### Exercise 3 - Three-line note

Make one template literal with three lines: Plan, Build, Review.

**Solution**

~~~js
const note = `Plan
Build
Review`;
console.log(note);
~~~

### Exercise 4 - Choose a label

Use a boolean called isOnline to make a message that says Online or Offline.

**Solution**

~~~js
const isOnline = false;
const label = `Status: ${isOnline ? "Online" : "Offline"}`;
console.log(label); // Status: Offline
~~~

## Coding challenges with solutions

### Challenge 1 - Receipt

Create a receipt showing an item name, quantity, unit price, and calculated total.

**Solution**

~~~js
const item = "Notebook";
const quantity = 3;
const unitPrice = 45;
const total = quantity * unitPrice;
const receipt = `Item: ${item}
Quantity: ${quantity}
Unit price: ${unitPrice}
Total: ${total}`;

console.log(receipt);
~~~

### Challenge 2 - Weekly progress

Create a multi-line progress note showing a learner's name, completed lesson count, and percentage out of 20 lessons.

**Solution**

~~~js
const learner = "Dev";
const lessonsCompleted = 13;
const percentage = (lessonsCompleted / 20) * 100;
const progressNote = `Learner: ${learner}
Lessons: ${lessonsCompleted} of 20
Progress: ${percentage}%`;

console.log(progressNote);
~~~

### Challenge 3 - Friendly delivery estimate

Use a person's name and number of delivery days to create a message. If the days value is 1, say tomorrow; otherwise include the number of days.

**Solution**

~~~js
const customer = "Ishan";
const deliveryDays = 1;
const timing = deliveryDays === 1 ? "tomorrow" : `in ${deliveryDays} days`;
const deliveryMessage = `Hi ${customer}, your package arrives ${timing}.`;

console.log(deliveryMessage);
~~~

## Chapter recap

- Template literals are strings enclosed in backticks.
- Interpolation uses a dollar sign and braces to include an expression.
- Expressions can calculate values before they are inserted.
- Template literals preserve line breaks and spacing.
- Use a separate variable when an embedded expression becomes complex.
- Choose template literals when they make the resulting text easier to read.

| [Previous: Store and Combine Text with JavaScript Strings](029-store-and-combine-text-with-javascript-strings.md) | [Next: Use Built-In Methods on JavaScript Strings](031-use-built-in-methods-on-javascript-strings.md) |
| --- | ---: |
## References

- [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
