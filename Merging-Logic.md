Data files support 4 types:
* String
* Integer
* List
* Dictionary
* NoneType

The following is the merging logic that dfm uses.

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

## A Dictionary
See [default behaviour](#defaultbehaviour)

# Merging A List Into...
## A String
See [default behaviour](#defaultbehaviour)
## An Integer
See [default behaviour](#defaultbehaviour)
## A List

## A Dictionary
See [default behaviour](#defaultbehaviour)
## A NoneType

# Merging A Dictionary Into...
## A String
See [default behaviour](#defaultbehaviour)

## An Integer
See [default behaviour](#defaultbehaviour)

## A List

## A Dictionary

## A NoneType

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