(( Regex tutorial ))
 

Regular expressions (regex or regexp) are extremely useful in extracting information from any text by searching for one or more matches of a specific search pattern (i.e. a specific sequence of ASCII or unicode characters).

 

One of the most interesting features is that once you’ve learned the syntax, you can actually use this tool in (almost) all programming languages ​​(JavaScript, Java, VB, C #, C / C++, Python, Perl, Ruby, Delphi, R, Tcl,  many others) with the slightest distinctions about the support of the most advanced features and syntax versions supported by the engines).

 

Basic topics :-
Quantifiers — * + ? and {}
abc*        matches a string that has ab followed by zero or more c 
abc+        matches a string that has ab followed by one or more c
abc?        matches a string that has ab followed by zero or one c
 
OR operator — | or []
a(b|c) matches a string that has a followed by b or c

a[bc]      same as previous
Character classes — \d \w \s and 
\d         matches a single character that is a digit 
\w         matches a word character (alphanumeric character plus underscore) 
\s         matches a whitespace character (includes tabs and line breaks)


For example, \D will perform the inverse match with respect to that obtained with \d.

\D         matches a single non-digit character 
---------------------

- Flags -
We are learning how to construct a regex but forgetting a fundamental concept: flags.

g (global) does not return after the first match, restarting the subsequent searches from the end of the previous match
m (multi-line) when enabled ^ and $ will match the start and end of a line, instead of the whole string
i (insensitive) makes the whole expression case-insensitive (for instance /aBc/i would match AbC)
-----------------------

Intermediate topics
Grouping and capturing — ()
a(bc) parentheses create a capturing group with value bc

a(?:bc)*        using ?: we disable the capturing group 
a(?<foo>bc)     using ?<foo> we put a name to the group 

Bracket expressions — []
[abc]            matches a string that has either an a or a b or a c -> is the same as a|b|c 
[a-c]            same as previous
[a-fA-F0-9]      a string that represents a single hexadecimal digit, case insensitively 
[0-9]%           a string that has a character from 0 to 9 before a % sign
[^a-zA-Z] a string that has not a letter from a to z or from A to Z. In this case the ^ is used as negation of the expression 


------------------------------------------------------------------


Advanced topics
Boundaries — \b and \B
Back-references — \1
Look-ahead and Look-behind — (?=) and (?<=)
 

---------------------------------------