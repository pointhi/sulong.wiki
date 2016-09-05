## When Tests are failing

it seems like some tests use the string representation of numbers, which are requrired in the english format:

```
LC_ALL=C mx su-tests
```