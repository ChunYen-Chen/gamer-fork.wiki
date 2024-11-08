<!-- NOTE: The code section (<pre> or ```) can not be indented in <table> -->

* [General Styles](#General-Styles)
* [`C` Styles](#`C`-Styles)
* [Python Styles](#Python-Styles)
* [Wiki Styles](#Wiki-Styles)

A few code styles can be checked by the script `tool/code_style/check_style.py` are labeled as 🎯 .

Click the :arrow_forward: to see the example of the style.

> [!IMPORTANT]
> If any of the styles reduces the readability of the code, please do ignore the style.

# General Styles
* 🎯 No trailing blanks
* 🎯 No tabs (excluding `Makefile_base`) 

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

<details>
<summary>One space after <code>;</code></summary>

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
</details>

<details>
<summary>No spaces in parenthesis</summary>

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
</details>

<details>
<summary>No spaces in condition</summary>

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
</details>

<details>
<summary><code>{</code> should be at the next line and have the same indent as <code>for</code></summary>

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
</details>

<details>
<summary>Add the for loop comment behind <code>}</code> with one space-separated</summary>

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
</details>

<details>
<summary>Align multiple loops for readability</summary>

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
</details>

## `while`
<details>
<summary>One space after <code>while</code></summary>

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
</details>

<details>
<summary>One space in parenthesis</summary>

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
</details>

<details>
<summary>One space in condition</summary>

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
</details>

<details>
<summary>Use two spaces to separate <code>||</code> and <code>&&</code></summary>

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
</details>

<details>
<summary><code>{</code> should be at the next line and have the same indent as <code>while</code></summary>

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
</details>

<details>
<summary>Add the while loop comment behind <code>}</code> with one space-separated</summary>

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
</details>

<details>
<summary>Align multiple loops/conditions for readability</summary>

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
</details>

## `if`
<details>
<summary>One space after <code>if</code></summary>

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
if( A == B  ||  B < C )
{
   ... your code here ...
} else if( D != E )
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
</details>

<details>
<summary>One space in parenthesis</summary>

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
if (A == B  ||  B < C)
{
   ... your code here ...
} else if (D != E)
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
</details>

<details>
<summary>One space in condition</summary>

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
if ( A==B  ||  B < C )
{
   ... your code here ...
} else if ( D!=E )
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
</details>

<details>
<summary>Use two spaces to separate <code>||</code> and <code>&&</code></summary>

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
if ( A == B || B < C )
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
</details>

<details>
<summary><code>{</code> should be at the next line and have the same indent as <code>if</code> and <code>else</code></summary>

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
if ( A == B  ||  B < C ) {
   ... your code here ...
} else if ( D != E ) {
   ... your code here ...
} else
{
   ... your code here ...
} // if ( A == B  ||  B < C ) ... else if ... else
</pre>
   </td>
</tr>

</table>
</details>

<details>
<summary>Add the if comment behind <code>}</code> with one space-separated</summary>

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
}// if ( A == B  ||  B < C ) ... else if ... else
</pre>
   </td>
</tr>

</table>
</details>

<details>
<summary>Short if (three spaces separated and aligned), add indent if next line</summary>

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
if ( A == B  ||  B < C )  ... short code ...
else if ( D != E )        ... short code ...
else                      ... short code ...
</pre>
<pre lang=c++>
if ( A == B  ||  B < C )
   ... short code ...
</pre>
   </td>
   <td>
<pre lang=c++>
if ( A == B  ||  B < C )  ... short code ...
else if ( D != E )   ... short code ...
else   ... short code ...
</pre>
<pre lang=c++>
if ( A == B  ||  B < C )
... short code ...
</pre>
   </td>
</tr>

</table>
</details>

<details>
<summary>One line if</summary>

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
( A == B  ||  B < C ) ? true : false;
</pre>
   </td>
   <td>
<pre lang=c++>
( A == B  ||  B < C ) ? true  :  false;
</pre>
   </td>
</tr>

</table>
</details>

<details>
<summary>Align multiple conditions for readability</summary>

<table>
<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>

<tr>
   <td>
<pre lang=c++>
if ( A == B  ||
     B < C )
{
   ... your code here ...
} else if ( D != E )
{
   ... your code here ...
} else
{
   ... your code here ...
} // if ( A == B  ||
//        B < C ) ... else if ... else
</pre>
   </td>
   <td>
<pre lang=c++>
if ( A == B  ||
   B < C )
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
</details>

## `switch`

## Preprocessors
<details>
<summary>Align <code>\</code></summary>
</details>

## Functions
<details>
<summary>No space between the function name and <code>(</code></summary>
</details>

<details>
<summary>One space in parenthesis</summary>
</details>

<details>
<summary>One space after <code>,</code></summary>
</details>

<details>
<summary>Add description before the function</summary>
</details>

<details>
<summary>Add function name after <code>}</code></summary>
</details>

## Comments
<details>
<summary>Trailing comment should be separated by one space</summary>
</details>

<details>
<summary>Alignment for multiple comments</summary>
</details>

## Variables
<details>
<summary>Global variables are in CAPS</summary>
</details>

<details>
<summary>Pointer</summary>
</details>

<details>
<summary>Other?</summary>
</details>

# Python Styles
## Comment

## for

## if

## raise

# Wiki Styles
## Links
<details>
<summary>in-file links</summary>
</details>

<details>
<summary>out-file links</summary>
</details>

## Code block

## tips/caution...

## files

## variables