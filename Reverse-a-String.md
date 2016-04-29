# Details

Reverse the provided string.

You may need to turn the string into an array before you can reverse it.

Your result must be a string.
<mark>hello world</mark>

## Elegant solution

```
function reverseString(str) {
  return str.split('').reverse().join('');
}

reverseString('hello'); // returns 'olleh'

```

or recursion version

```
function reverseString(str) {
  return str.length ? str[str.length - 1] + reverseString(str.slice(0, str.length - 1)) : '';
}

reverseString('hello'); // returns 'olleh'

```