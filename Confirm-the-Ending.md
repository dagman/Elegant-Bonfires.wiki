# Details

Check if a string (first argument, `str`) ends with the given target string (second argument, `target`).

## Elegant Solution

```
function confirmEnding(str, target) {
  return target === str.slice(str.lastIndexOf(target));
}

confirmEnding("Bastian", "n"); // returns true
```