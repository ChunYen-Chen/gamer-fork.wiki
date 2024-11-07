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

## `for`
* One space after `for`
* One space after `;`
* No spaces in parenthesis
* No spaces in condition
* `{` should be at the next line and have the same indent as `for`
* Add the for loop comment behind `}` with one space-separated
* Align multiple loops for readability 

<table>
<!-- title -->
<tr>
<th align="center" colspan="2">Three</th>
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
} // for (int i=0; i<10; i++)
</pre>
   </td>
</tr>

<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>
</table>

## `while`
* One space after `while`
* One space in parenthesis
* One space in condition
* Use two spaces to separate `||` and `&&`
* `{` should be at the next line and have the same indent as `while`
* Add the while loop comment behind `}` with one space-separated
* Align multiple loops for readability 

<table>
<!-- title -->
<tr>
<th align="center" colspan="2">Three</th>
</tr>

<tr>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
}
</pre>
   </td>
   <td>
<pre lang=c++>
for (int i=0; i<10; i++)
{
   ... your code here ...
}
</pre>
   </td>
</tr>

<tr>
<td align="center" width="1000"> Good style </td>
<td align="center" width="1000"> Bad style  </td>
</tr>
</table>


## `if`
* One space after `if`
* One space in parenthesis
* One space in condition
* Use two spaces to separate `||` and `&&`
* `{` should be at the next line and have the same indent as `if` and `else`
* Add the if comment behind `}` with one space-separated
* Align multiple `if` for readability 

## Preprocessors

## Functions
* No space between the function name and `(`
* One space in parenthesis
* One space after `,`
* Add description before the function
* Add function name after `}`

## General Comments
* 🎯 `//` always starts from the beginning of the line only comment
* Trailing comment should be separated by one space
* Alignment for multiple comments

## Variables
* Global variables are in CAPS
* Other?

# Wiki Styles
## Links
* in-file links
* out-file links