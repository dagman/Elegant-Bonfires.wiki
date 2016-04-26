# Details
Return the length of the longest word in the provided sentence.

Your response should be a number.

## Elegant solution

```
function findLongestWord(str) {
  return Math.max.apply(null, str.split(' ').map(function(el) {return el.length;}));
}

findLongestWord('The quick brown fox jumped over the lazy dog'); // returns 6

```