<!-- NOTE: The code section (<pre> or ```) can not be indented in <table> -->

* [General Styles](#General-Styles)
* [`C` Styles](#`C`-Styles)
* [Wiki Styles](#Wiki-Styles)

A few code styles can be checked by the script `tool/code_style/check_style.py` are labeled as 🎯 .

# General Styles
* 🎯 No trailing blanks
* 🎯 No tabs (excluding `Makefile_base`)
* Always align your code!!!

# `C` Styles
* The indent is 3 spaces
* 🎯 If the line only has comment, the comment always starts from the beginning
* 🎯 `#` of the preprocessor always starts at the beginning of the line

## `for`
<details>
<summary>One space after <code>for</code></summary>

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
   <td>
<pre lang=c++>
for(int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

</table>
</details>

* One space after `;`

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
   <td>
<pre lang=c++>
for (int i=0;i<10;i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

</table>

* No spaces in parenthesis

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
   <td>
<pre lang=c++>
for ( int i=0; i<10; i++ )
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

</table>

* No spaces in condition

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
   <td>
<pre lang=c++>
for (int i = 0; i < 10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

</table>

* `{` should be at the next line and have the same indent as `for`

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++) {
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

</table>

* Add the for loop comment behind `}` with one space-separated

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
} // for (int i=0; i<10; i++)
</pre>
   </td>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
}// for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

</table>

* Align multiple loops for readability 

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<2;   i++)
for (int j=0; j<10;  j++)
for (int k=0; k<100; k++)
{
   ... your code here ...
} // for (i, j, k)
</pre>
   </td>
   <td>
<pre lang=c++>
for (int i=0; i<2; i++)
for (int j=0; j<10; j++)
for (int k=0; k<100; k++)
{
   ... your code here ...
} // for (i, j, k)
</pre>
   </td>
</tr>

</table>

## `while`
* One space after `while`

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
</tr>

</table>

* One space in parenthesis

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while (step < 100  ||  time < 1.0)
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
</tr>

</table>

* One space in condition

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while ( step<100  ||  time<1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
</tr>

</table>

* Use two spaces to separate `||` and `&&`

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while ( step < 100 || time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
</tr>

</table>

* `{` should be at the next line and have the same indent as `while`

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 ) {
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
</tr>

</table>

* Add the while loop comment behind `}` with one space-separated

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
}// while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
</tr>

</table>

* Align multiple loops/conditions for readability 

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
while ( step < 100  ||  time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||  time < 1.0 )
</pre>
   </td>
   <td>
<pre lang=c++>
while ( step < 100  ||
        time < 1.0 )
{
   ... your code here ...
} // while ( step < 100  ||
//           time < 1.0 )
</pre>
   </td>
</tr>

</table>


## `if`
* One space after `if`

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
if ( A == B  ||  B < C )
{
   ... your code here ...
} else if ( D != E )
{
   ... your code here ...
} else
{
   ... your code here ...
} // if ( A == B  ||  B < C ) ... else if ... else
</pre>
   </td>
   <td>
<pre lang=c++>
if ( A == B  ||  B < C )
{
   ... your code here ...
} else if ( D != E )
{
   ... your code here ...
} else
{
   ... your code here ...
} // if ( A == B  ||  B < C ) ... else if ... else
</pre>
   </td>
</tr>

</table>

* One space in parenthesis


* One space in condition


* Use two spaces to separate `||` and `&&`


* `{` should be at the next line and have the same indent as `if` and `else`


* Add the if comment behind `}` with one space-separated


* Short if


* One line if


* Align multiple conditions for readability



## switch

## Preprocessors
* Align `\`

## Functions
* No space between the function name and `(`
* One space in parenthesis
* One space after `,`
* Add description before the function
* Add function name after `}`

## Comments
* Trailing comment should be separated by one space
* Alignment for multiple comments

## Variables
* Global variables are in CAPS
* Pointer
* Other?

# Wiki Styles
## Links
* in-file links
* out-file links

## Code block

## tips/caution...

## files

## variables