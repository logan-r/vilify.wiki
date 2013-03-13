## File Names
File names and directory names should be all lower-case with an underscore (`_`) to separate words.<br />
Example: `my_file.js`

## Documentation
Every code file should contain a header comment clearly explaining the purpose of the file. Example:
`physics.js`<br />
<pre>
/*!
 * physics.js
 * Math and physics functions used by the game engine.
 */
</pre>
Major functions and methods should have header comments explaining what the function does, it's parameters, and what it returns. Example:
<pre>
/**
 * Sets the width of the canvas.
 * width: (int) The width to set the canvas to.
 */
function setWidth( width ) { }
</pre>

## Indentation
Use tab for indentation, and use space for aligning things.
<pre>
var a     = 1, // Spaces
    b     = 1, // Spaces
    c     = 1, // Spaces
    hello = 1

while ( true ) {
    console.log( "Hello World!" ); // Tab
}
</pre>

## Spacing
Spacing is your friend. It makes everything more readable. Put a space before and after operators (`+`, `+=`, `-`, `-=`, `*`, `*=`, etc.) Put a space after opening parentheses and before closing parentheses except when next to a curly brace (i.e. `({`, `})`, would have no space). Put a space before the opening parentheses and after the closing parentheses in control statements (`if ( ... ) {`, `for ( ... ) {`, `while ( ... ) {`, etc.)<br /><br />
There should only be one variable declaration/initialization per line. Example:
<pre>
var x = 2, // Good
    y = 3, // Good
    z = 4, w = 5; // Bad
</pre>