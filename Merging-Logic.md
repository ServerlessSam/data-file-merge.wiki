Data files support 4 types:
* String
* Integer
* List
* Dictionary
* NoneType

the following table summarises the behaivior:

| → Merging with \| ↓ Merging into | Str                           | Int                                    | List                                                   | Dict                                                   | None      |
|----------------------------------|-------------------------------|----------------------------------------|--------------------------------------------------------|--------------------------------------------------------|-----------|
| String                           | [default](#defaultbehaviour)  | [default](#defaultbehaviour) | [default](#defaultbehaviour)                           | [default](#defaultbehaviour)                 | No effect |
| Integer                          | [default](#defaultbehaviour)  | Value becomes sum of the two ints      | [default](#defaultbehaviour)                           | [default](#defaultbehaviour)                           | No effect |
| List                             | Append existing list with str | Append existing list with int          | Elements of merging list are appended to original list | Append existing list with dict                          | No effect |
| Dictionary                       | [default](#defaultbehaviour)  | [default](#defaultbehaviour)           | [default](#defaultbehaviour)                           | Dictionaries are merged. Conflicting keys throw errors | No effect |
| NoneType                         | Str becomes the value         | Int becomes the value                  | List becomes the value                                 | Dict becomes the value                                 | No effect |

# Default Behaviour
The initial value is converted into a list (with the original value being at index `0`) and the list is appended by the merging object.
## Examples
A string merging into string
```json5
{
  "Original" : "foo", // The original string
  "Merging" : "bar", // The string to merge in
  "Result" : [
   "foo",
   "bar"
  ]
}
```

A dict merging into an integer
```json5
{
  "Original" : 123, // The original int
  "Merging" : {  // The dictionary to merge in
    "foo" : "bar"
  },
  "Result" : [
    123,
    {
     "foo" : "bar"
    }
  ]
}
```

# Merging A String Into...
## A String
See [default behaviour](#defaultbehaviour)

## An Integer
See [default behaviour](#defaultbehaviour)

## A List
The original list is appended by the string.
```json5
{
  "Original" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123
  ],
  "Merging" : "hello world", // The string to merge in
  "Result" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123,
    "hello world"
  ]
}
```

## A Dictionary
See [default behaviour](#defaultbehaviour)

# Merging An Integer Into...

## A String
See [default behaviour](#defaultbehaviour)

## An Integer
The resulting integer is the sum of the orginal and merging integers.
```json5
{
  "Original" : 10,  // The original int
  "MergingIn" : 5,  // The int to merge in
  "Result" : 15
}
```

## A List
The original list is appended by the integer.
```json5
{
  "Original" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123
  ],
  "Merging" : 456, // The int to merge in
  "Result" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123,
    456
  ]
}
```

## A Dictionary
See [default behaviour](#defaultbehaviour)

# Merging A List Into...
## A String
See [default behaviour](#defaultbehaviour)
## An Integer
See [default behaviour](#defaultbehaviour)
## A List
The Elements of the list being merged in are appended to the original list
```json5
{
  "Original" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123
  ],
  "Merging" : [  // The dict to merge in
    {
      "hello" : "world"
    },
    456
  ],
  "Result" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123,
    {
      "hello" : "world"
    },
    456
  ]
}
```

## A Dictionary
See [default behaviour](#defaultbehaviour)
## A NoneType
The list becomes the value
```json5
{
  "Original" : null,  // Original value is null
  "Merging" : [  // List to merge in
    "foo",
    "bar"
  ],
  "Result" : [  // Result of merge is simply the list merging in
    "foo",
    "bar"
  ]
}
```

# Merging A Dictionary Into...
## A String
See [default behaviour](#defaultbehaviour)

## An Integer
See [default behaviour](#defaultbehaviour)

## A List
The original list is appended by the dictionary.
```json5
{
  "Original" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123
  ],
  "Merging" : {  // The dict to merge in
    "hello" : "world"
  },
  "Result" : [  // The original list
    "foo",
    {
      "bar" : "baz"
    },
    123,
    {
      "hello" : "world"
    }
  ]
}
```

## A Dictionary
Dictionaries are combined. Any comflicting keys will raise an error
```json5
{
  "Original" : {  // Original dict
    "foo" : "bar"
  },
  "Merging" : {  // Dict to merge in
    "hello" : "world"
  },
  "Result" : {
    "foo" : "bar",
    "hello" : "world"
  }
}
```

## A NoneType
The dictionary becomes the value
```json5
{
  "Original" : null,  // Original value is null
  "Merging" : {  // Dict to merge in
    "foo" : "bar"
  },
  "Result" : {  // Result is simply the dict being merged in
    "foo" : "bar"
  },
}
```

# Merging A NoneType Into...

## A String
Nothing happens...
## An Integer
Nothing happens...
## A List
Nothing happens...
## A Dictionary
Nothing happens...
## A NoneType
Nothing happens...