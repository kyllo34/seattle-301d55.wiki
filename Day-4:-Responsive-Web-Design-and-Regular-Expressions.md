# Regex
`startWith()` is a method that can be operated on string to see if it contains a defined string and returns a boolean.
Regex is a sequence of characters that define an expression.
- `[a-h]` is an expression that will match all characters in the range
- `\d` will match all digits
- `let regex = /\d/g; regex.test(str);` will test for digits
- `.replace()` will replace a desired block with whatever you want.
-`/\s/g` where s is a space and g is global as in it wants you to grab each instance of the desired string
# RWD
- You can arrange block elements in a grid patter by using the modifier `display: grid`
- `grid-column-start: #` and `grid-column-end: #` decides the start and end of the selected columns
- `grid-column-end: span 2` spans the column from the desired start or end if the start is specified first.
- `grid-column: #/#` sets the start and end at once
- You can use the span keyword in the shorthand as well `grid-column: span #/#`
- `grid-row-start` can be used in the same way but just vertically
- `grid-area: #/#/#/#` takes in 4 values to select an area of the grid

 


