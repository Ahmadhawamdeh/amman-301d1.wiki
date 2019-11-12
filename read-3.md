- Handlebars -
Handlebars.js (Links to an external site.) is a popular templating engine that is powerful, simple to use and has a large community. It is based on the Mustache (Links to an external site.) template language, but improves it in several important ways. With Handlebars, you can separate the generation of HTML from the rest of your JavaScript and write cleaner code.

Adding it to your project
Adding handlebars to your project is pretty straightforward. Just go to  (Links to an external site.)http://handlebarsjs.com/ (Links to an external site.) , and click the download button to get the latest version. At the moment of writing, this is version 2.0.0. Now all you have to do is to include the library in your html with a regular <script> tag.

// From File
<script src="handlebars-v2.0.0.js"></script>

// From CDN
<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>
--------------------

1. Templates
Once you have the library in place, you can start writing templates. The recommended way of adding templates to your page is by including them in <script> tags with a special type. The type attribute is important, otherwise the browser will attempt to parse them as JavaScript (which they are not).

2. Expressions
To build up from the previous example, any data that you print out in an {{ }} expression, will automatically get HTML escaped by handlebars. This is a great security feature, but some times you might wish to print raw HTML. In this case you will use the triple curly brace expression {{{ }}}.

3. Context
Handlebars builds on the best features of Mustache (Links to an external site.). And one these is the concept of context - the object where properties you include in curly braces are looked up. Every template you write has a context.

4. Helpers
Handlebars doesn't allow you to write JavaScript directly within templates. Instead, it gives you helpers. These are JavaScript functions that you can call from your templates, and help you reuse code and create complex templates. To call a helper, just use it as an expression - {{helpername}}. You can pass parameters as well - {{helpername 12345}}, which are passed as parameters to your helper function.

5. Block helpers
Block helpers (Links to an external site.) are just like the regular ones, but they have an opening and a closing tag (like the #if and #eachbuilt-ins). These helpers can modify the HTML and content they are wrapped around. They are a bit more complicated to create, but are very powerful. You can use them to reuse functionality or to create large blocks of HTML in a reusable way (for example lists of items that you use on many places in your app).

-----------------------------------------

Guide to Flexbox
 

Our comprehensive guide to CSS flexbox layout. This complete guide explains everything about flexbox, focusing on all the different possible properties for the parent element (the flex container) and the child elements (the flex items). It also includes history, demos, patterns, and a browser support chart.
display :-
This defines a flex container; inline or block depending on the given value. It enables a flex context for all its direct children.

.container {

                     display: flex; /* or inline-flex */

                         }

-----------------------------------

flex-direction:-
 

This establishes the main-axis, thus defining the direction flex items are placed in the flex container. Flexbox is (aside from optional wrapping) a single-direction layout concept. Think of flex items as primarily laying out either in horizontal rows or vertical columns.

.container {

                          flex-direction: row | row-reverse | column | column-reverse;

                         }

-------------------------------

Examples:-
.parent {

                 display: flex;

                 height: 300px; /* Or whatever */

                    }

.child {

                  width: 100px; /* Or whatever */

                 height: 100px; /* Or whatever */

                  margin: auto; /* Magic! */

              }