| [Previous: Use Built-In Methods on JavaScript Strings](031-use-built-in-methods-on-javascript-strings.md) | [Next: Use the JavaScript String Reference](033-use-the-javascript-string-reference.md) |
| --- | ---: |

# 032 - Find Text Inside JavaScript Strings

**Course section:** JavaScript strings  
**Prerequisites:** Chapters 001 to 031. You should know string methods, arrays, and basic expressions.  
**Core idea:** Search methods can locate text, check whether text exists, or collect matches from a string.

## Find the first position with indexOf

indexOf returns the position of the first match. Positions start at zero. If the text is not found, it returns -1.

~~~js
const message = "Learn JavaScript one step at a time.";

console.log(message.indexOf("JavaScript"));
console.log(message.indexOf("Python"));
~~~

Use the result to check whether text exists:

~~~js
const hasTopic = message.indexOf("JavaScript") !== -1;
console.log(hasTopic);
~~~

You can provide a starting position as a second argument:

~~~js
const repeated = "go, go, go!";

console.log(repeated.indexOf("go"));
console.log(repeated.indexOf("go", 1));
~~~

The second search starts at position 1, so it skips the first match.

## Find the last position with lastIndexOf

lastIndexOf searches from the end and returns the position of the final match. It also returns -1 when no match exists.

~~~js
const filePath = "images/profile/avatar.png";

console.log(filePath.lastIndexOf("/"));
console.log(filePath.lastIndexOf("."));
~~~

The optional second argument limits how far back the search begins.

~~~js
const repeated = "go, go, go!";

console.log(repeated.lastIndexOf("go"));
console.log(repeated.lastIndexOf("go", 5));
~~~

## Search with search

search returns the position of the first match. It accepts plain text or a regular expression, but it does not accept a start position.

~~~js
const notice = "Your order is ready.";

console.log(notice.search("order"));
console.log(notice.search(/ready/));
console.log(notice.search("missing"));
~~~

For ordinary text, indexOf is useful when you need a starting position. search can use a regular expression when a pattern is helpful.

## Check for a value with includes

includes returns true when the string contains the requested value and false otherwise.

~~~js
const announcement = "The workshop begins on Friday.";

console.log(announcement.includes("Friday"));
console.log(announcement.includes("Monday"));
~~~

It is case-sensitive. An optional starting position lets the search begin later in the text:

~~~js
const phrase = "JavaScript makes pages interactive.";

console.log(phrase.includes("JavaScript"));
console.log(phrase.includes("JavaScript", 1));
~~~

For case-insensitive checks, normalize both strings first:

~~~js
const typedWord = "SCRIPT";
const text = "JavaScript";

const found = text.toLowerCase().includes(typedWord.toLowerCase());
console.log(found);
~~~

## Check the beginning and ending

startsWith checks the beginning of a string. endsWith checks its end. Both return booleans and are case-sensitive.

~~~js
const imageName = "portrait.png";

console.log(imageName.startsWith("portrait"));
console.log(imageName.endsWith(".png"));
console.log(imageName.endsWith(".jpg"));
~~~

startsWith accepts an optional position from which to check:

~~~js
const address = "https://example.test";

console.log(address.startsWith("example", 8));
~~~

endsWith accepts an optional end position. The part before that position is treated as the string being checked:

~~~js
const announcement = "JavaScript is useful";

console.log(announcement.endsWith("is", 13));
~~~

## Collect matches with match

match returns the first match information when used with a regular expression without the global flag. With the global flag, it returns an array of all matching text.

~~~js
const sentence = "red, blue, red, green";
const firstMatch = sentence.match(/red/);
const everyMatch = sentence.match(/red/g);

console.log(firstMatch[0]);
console.log(everyMatch);
~~~

Add the i flag to ignore case and the g flag to collect every match:

~~~js
const labels = "Bug, feature, BUG";
const bugMatches = labels.match(/bug/gi);

console.log(bugMatches);
~~~

When there is no match, match returns null. Check the result before reading an array item:

~~~js
const result = "quiet day".match(/storm/);

if (result === null) {
    console.log("No match found");
} else {
    console.log(result[0]);
}
~~~

## Get every match with matchAll

matchAll returns an iterator containing match information. A regular expression passed to matchAll must use the global flag. Convert the iterator to an array when you want to inspect all results together.

~~~js
const line = "cat 12, dog 8, bird 3";
const matches = [...line.matchAll(/\d+/g)];

console.log(matches.map((match) => match[0]));
~~~

matchAll is useful when you need each match's position as well as its text:

~~~js
const line = "A2 and B7";
const matches = [...line.matchAll(/[A-Z]\d/g)];

for (const match of matches) {
    console.log(match[0], match.index);
}
~~~

The g flag is required for a regular expression used with matchAll.

## Choose a search method

| Goal | Useful method |
| --- | --- |
| Find first position of plain text | indexOf |
| Find last position of plain text | lastIndexOf |
| Check whether text is present | includes |
| Check a prefix or suffix | startsWith or endsWith |
| Search with a regular expression and get its position | search |
| Get matching text | match |
| Get each match and its position | matchAll |

## Common mistakes

- Treating -1 as a valid position. It means the search did not find the text.
- Forgetting that positions start at zero.
- Expecting a search to ignore uppercase and lowercase differences.
- Using search when you need a start-position argument. Use indexOf for that.
- Calling matchAll with a regular expression that has no g flag.
- Assuming match always returns an array. No match produces null.
- Expecting includes to accept a regular expression. It checks for a string value.

## Exercises with solutions

### Exercise 1 - Check for a file ending

Check whether the file name ends in .css.

~~~js
const fileName = "theme.css";
console.log(fileName.endsWith(".css"));
~~~

### Exercise 2 - Find the second occurrence

Find the position of the second occurrence of the word sun.

~~~js
const skyNote = "sun, cloud, sun";
const firstPosition = skyNote.indexOf("sun");
const secondPosition = skyNote.indexOf("sun", firstPosition + 1);

console.log(secondPosition);
~~~

### Exercise 3 - Count matching words

Count how many times the word "go" appears, ignoring case.

~~~js
const instruction = "Go now, then go again.";
const matches = instruction.match(/go/gi);
const count = matches === null ? 0 : matches.length;

console.log(count);
~~~

### Exercise 4 - Check a secure URL prefix

Check whether a URL begins with https://.

~~~js
const pageUrl = "https://learn.example";
console.log(pageUrl.startsWith("https://"));
~~~

## Coding challenges with solutions

### Challenge 1 - Find a file extension

Return the lowercase extension after the final dot. If there is no dot, report that the file has no extension.

~~~js
const documentName = "Course.NOTES.MD";
const dotPosition = documentName.lastIndexOf(".");

if (dotPosition === -1) {
    console.log("No extension");
} else {
    console.log(documentName.slice(dotPosition + 1).toLowerCase());
}
~~~

### Challenge 2 - Find every hashtag

Collect all hashtags made of a number sign followed by letters or digits.

~~~js
const post = "Learning #JavaScript and #Web2 today";
const hashtags = [...post.matchAll(/#[a-z0-9]+/gi)].map(
    (match) => match[0],
);

console.log(hashtags);
~~~

### Challenge 3 - Locate a keyword without matching case

Find whether the keyword appears in a note and print its first position. If it does not appear, print a clear message.

~~~js
const note = "Practice JavaScript every day.";
const keyword = "javascript";
const position = note.toLowerCase().indexOf(keyword.toLowerCase());

if (position === -1) {
    console.log("Keyword not found");
} else {
    console.log("Keyword starts at position", position);
}
~~~

## Review

- indexOf and lastIndexOf return a position or -1.
- includes, startsWith, and endsWith return true or false.
- search can use regular expressions but has no start-position argument.
- match returns match data, and matchAll can provide every match with its position.
- Search methods are case-sensitive unless you normalize text or use a regular expression flag.

| [Previous: Use Built-In Methods on JavaScript Strings](031-use-built-in-methods-on-javascript-strings.md) | [Next: Use the JavaScript String Reference](033-use-the-javascript-string-reference.md) |
| --- | ---: |
## References

- [String.prototype.includes()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)
