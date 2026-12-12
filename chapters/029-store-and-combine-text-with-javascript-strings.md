| [Previous: Understand How JavaScript Controls Program Flow](028-understand-how-javascript-controls-program-flow.md) | [Next: Format Text with JavaScript Template Literals](030-format-text-with-javascript-template-literals.md) |
| --- | ---: |

# 029 - Store and Combine Text with JavaScript Strings

**Course section:** JavaScript strings  
**Prerequisites:** Chapters 001 to 028. You should know variables, values, and console output.  
**Core idea:** A string is text written inside quotes. Strings can contain letters, spaces, punctuation, and special characters.

## Create a string

Use single or double quotes to create a string:

~~~js
const firstName = "Mira";
const greeting = 'Welcome';

console.log(firstName);
console.log(greeting);
~~~

Both quote styles create strings. Choose a style and use it consistently in a project.

## Place quotes inside a string

Use the quote style that does not conflict with the text inside:

~~~js
const sentence = "It's a sunny day.";
const quote = 'She said, "Hello!"';
~~~

If the inside and outside quotes are the same, escape the inner quote with a backslash:

~~~js
const sentence = 'It\'s a sunny day.';
const quote = "She said, \"Hello!\"";
~~~

The backslash tells JavaScript that the quote belongs to the string and does not end it.

## Use common escape characters

An escape sequence represents a character that is hard to type directly inside a string.

~~~js
const lineBreak = "First line\nSecond line";
const tabbed = "Name:\tMira";
const path = "C:\\projects\\notes";

console.log(lineBreak);
console.log(tabbed);
console.log(path);
~~~

- A backslash followed by n makes a new line.
- A backslash followed by t makes a tab.
- A doubled backslash represents one literal backslash.
- A backslash before a quote lets that quote appear inside a matching quote style.

## Find the length

The length property gives the number of UTF-16 code units in a string. For basic English text, it usually matches the visible character count.

~~~js
const label = "JavaScript";
console.log(label.length); // 10
~~~

Spaces count too:

~~~js
const message = "Hi there";
console.log(message.length); // 8
~~~

Some emoji and combined Unicode characters use more than one code unit, so length may not always equal the number of visible symbols.

## Join strings with the plus operator

The plus operator can join strings. This is called concatenation.

~~~js
const first = "Asha";
const last = "Rao";
const fullName = first + " " + last;

console.log(fullName);
~~~

The space is also a string, so include it when words should not run together.

## Join several lines of a statement

For a long message, use concatenation or a template literal. Concatenation works with quoted strings:

~~~js
const note = "Bring a notebook " +
    "and a pencil to class.";

console.log(note);
~~~

The plus joins the two pieces into one string. The line break in the source is not included in the result.

## Strings are primitive values

A quoted string is a primitive value:

~~~js
const city = "Pune";
console.log(typeof city); // "string"
~~~

Avoid creating strings with new String(). That creates an object rather than a string primitive and can lead to confusing comparisons.

~~~js
const plainText = "hello";
const wrappedText = new String("hello");

console.log(typeof plainText);   // "string"
console.log(typeof wrappedText); // "object"
~~~

Use ordinary string literals for everyday text.

## Strings cannot be changed in place

String values are immutable. A method or operation creates a new string rather than changing the original value.

~~~js
let word = "sun";
word = word + "rise";

console.log(word); // sunrise
~~~

The variable now refers to the new combined string. The original string value was not edited character by character.

## Common mistakes

- Starting a string with one quote type and ending with another.
- Forgetting to escape a quote that matches the string's outer quote.
- Using one backslash when the string needs a literal backslash.
- Forgetting that spaces and punctuation count toward length.
- Expecting a source-code line break to appear in the string.
- Using new String() instead of a primitive string.
- Joining text without adding needed spaces.

## Exercises with solutions

### Exercise 1 - Save a message

Create a string that says Welcome to JavaScript and print it.

**Solution**

~~~js
const message = "Welcome to JavaScript";
console.log(message);
~~~

### Exercise 2 - Include quotation marks

Create a string that prints: The sign says "Open".

**Solution**

~~~js
const sign = 'The sign says "Open".';
console.log(sign);
~~~

### Exercise 3 - Two lines

Store a string with the words Ready and Go on separate lines.

**Solution**

~~~js
const steps = "Ready\nGo";
console.log(steps);
~~~

### Exercise 4 - Full name and length

Join a first name and last name with a space, then print the result and its length.

**Solution**

~~~js
const firstName = "Ari";
const lastName = "Sen";
const fullName = firstName + " " + lastName;

console.log(fullName);        // Ari Sen
console.log(fullName.length); // 7
~~~

## Coding challenges with solutions

### Challenge 1 - Contact card

Store a person's name, city, and email address. Combine them into a three-line contact card.

**Solution**

~~~js
const name = "Riya Das";
const city = "Kochi";
const email = "riya@example.com";
const card = "Name: " + name + "\nCity: " + city + "\nEmail: " + email;

console.log(card);
~~~

### Challenge 2 - Escape a Windows path

Create a string that displays C:\work\javascript\notes with backslashes.

**Solution**

~~~js
const folderPath = "C:\\work\\javascript\\notes";
console.log(folderPath);
~~~

### Challenge 3 - Build a short invitation

Use string concatenation to create an invitation that includes a guest name, an event, and a place. Include spaces and punctuation so the result reads naturally.

**Solution**

~~~js
const guest = "Sam";
const event = "Game Night";
const place = "Studio 4";
const invitation = "Hi " + guest + ", join us for " + event + " at " + place + "!";

console.log(invitation);
~~~

## Chapter recap

- Strings store text and can use single or double quotes.
- Use escaping when a quote conflicts with the surrounding quotes.
- Escape sequences can add line breaks, tabs, and literal backslashes.
- The length property counts UTF-16 code units.
- The plus operator joins strings.
- String values are primitive and immutable.
- Prefer string literals over String objects.

| [Previous: Understand How JavaScript Controls Program Flow](028-understand-how-javascript-controls-program-flow.md) | [Next: Format Text with JavaScript Template Literals](030-format-text-with-javascript-template-literals.md) |
| --- | ---: |
## References

- [Text formatting: strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Text_formatting)
