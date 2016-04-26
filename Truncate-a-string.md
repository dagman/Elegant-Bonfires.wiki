# Details

Truncate a string (first argument) if it is longer than the given maximum string length (second argument). Return the truncated string with a `...` ending.

Note that inserting the three dots to the end will add to the string length.

However, if the given maximum string length `num` is less than or equal to 3, then the addition of the three dots does not add to the string length in determining the truncated string.

## Elegant Solution

```
function truncateString(str, num) {
  var count = num < 3 ? num : num - 3; 
  if(str.length > num) {
    str = str.slice(0, count) + '...'; 
  }
  return str;
}
truncateString("A-", 1); // returns 'A...'

```