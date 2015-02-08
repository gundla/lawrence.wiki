The goal of this document is to provide a common guideline for JavaScript development. Conforming to these guidelines will help the entire team follow the code easily and provide for maintenance going forward.

##Contents
* [Directory Hierarchy](#directory-hierarchy)
* [Editor](#editor-configuration)
* [Documentation](#documentation)
* [Coding Style](#coding-style)
  * [Arrays](#arrays)
    * [Shortcuts](#array-shortcuts) 
  * [Blocks](#blocks)
  * [Conditional Expressions & Equality](#conditional-expressions--equality)
  * [Curly Braces](#curly-braces)
  * [Functions](#functions)
    * [Closures](#closures)
    * [Method & Property Definitions](#method--property-definitions)
  * [Naming Convention](#naming-convention)
  * [Native Functions](#native-functions)
  * [Objects](#objects)
    * [Notation](#notation)
    * [Shortcuts](#shortcuts) 
  * [Semicolons](#semicolons)
    * [Problem](#problem) 
    * [Solution](#solution)
  * [Types](#types)
  * [Variables](#variables)
* [Contributors](#contributors)

##Directory Hierarchy

As with any application with a lot of moving parts, it's best to structure them in a directory hierarchy. We organize 
our codebase by creating high level division by component types, and lower level division by functionality.

The result would look something like this for any standard web application:

    * assets
        * javascript
            * components
                * component
            * config
                app
            * libs
                jquery
                underscore
            * pages
                * page
        * stylesheets
            * components
                * component
            * pages
                * page        
            base
            reset
            responsive
         
##Editor

You may choose to use whichever editor you feel comfortable working with. However, you'll need to modify the editor to support 
the following:

* Use soft-tabs with a two space indent.
* Trim all whitespace on save.
* Convert all tabs to spaces on save.
* Insert a new line at the end of the document on save.

**Note:** [Sublime Text](http://www.sublimetext.com/) is a very powerful and popular editor among the Gemini team.

##Documentation

Use [JSDoc](http://usejsdoc.org/) to the best of your ability. Well-documented code 
provides a clear understanding of what is going on, and helps others get up to speed quickly.

* Make comments meaningful.
* Keep comments up-to-date.
* Save block comments for formal documentation.

**Example**
```javascript
// bad
var events = [];  // is current tab

// good
// collection of calendar events
var events = [];

/**
 * Paints the events on the calendar
 * @param  {Array}  The collection of calendar events
 * @return {Object} The calendar object
 */
function paint(events){
  // do something with events
  return this;
}
```

##Coding Style
The following rules are a combination of my own best practices, and rules defined within the 
[Google](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml), 
[Mozilla](https://developer.mozilla.org/en-US/docs/Developer_Guide/Coding_Style),
[Airbnb](https://github.com/airbnb/javascript),
[jQuery](http://contribute.jquery.org/style-guide/js/), or 
[Crockford](http://javascript.crockford.com/code.html) style guides.

####Arrays
* Use the literal syntax `[]` instead of `new Array()` for initialization.
* No space between brackets.
* Use single quotes when listing elements.
* Use a comma followed by a single space when defining the element list.
* Multi-line array initializers are indented 2 spaces, with the braces on their own line, just like blocks.

**Example**

```javascript
// bad - initializer
var numbers = new Array();

// good - initializer
var numbers = [];

// bad - spacing
var numbers =[ 1, 2, 3, ];

// good - spacing
var numbers = [1, 2, 3];

// bad - multi-line initializer 
this.paintings = ['"Mona Lisa" by Leonardo da Vinci', '"Starry Night" by Vincent van Gogh', '"The Last Supper" by Leonardo da Vinci', '"The Creation of Adam" by Michelangelo', '"Guernica" by Pablo Picasso', '"Girl with a Pearl Earring" by Johannes Vermeer', '"The Scream" by Edvard Munch', '"The Night Watch" by Rembrandt van Rijn', '"Water Lilies" by Claude Monet', '"Water Lilies" by Claude Monet', '"Birth of Venus" by Sandro Botticelli'];

// good - multi-line initializer 
this.paintings = [
  '"Mona Lisa" by Leonardo da Vinci',
  '"Starry Night" by Vincent van Gogh',
  '"The Last Supper" by Leonardo da Vinci',
  '"The Creation of Adam" by Michelangelo',
  '"Guernica" by Pablo Picasso',
  '"Girl with a Pearl Earring" by Johannes Vermeer',
  '"The Scream" by Edvard Munch',
  '"The Night Watch" by Rembrandt van Rijn',
  '"Water Lilies" by Claude Monet',
  '"Water Lilies" by Claude Monet',
  '"Birth of Venus" by Sandro Botticelli'
];
```
####Array Shortcuts
Use [Array.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice) when copying an Array.

```javascript
// bad - all of this
var len = items.length,
    itemsCopy = [],
    i;

for(i = 0; i < len; i++){
  itemsCopy[i] = items[i];
}

// good - just this
var itemsCopy = items.slice();
```

Use [Array.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice) when converting arguments from a NodeList to Array.

```javascript
var args = Array.prototype.slice.call(arguments);
```
---

####Blocks

* Always use braces with multi-line blocks.

```javascript
// bad
if(something)
  return false;

// good
if(something) return false;

// good
if(something){
  return false;
}


// bad
function helper(){ return false; }

// good
function helper(){
  return false;
}

// good
var helper = function(){
  return false;
};
```

---

####Conditional Expressions & Equality
* Use `===` and `!==` over `==` and `!=`.
* Conditional expressions are evaluated using coercion with the `ToBoolean` method and always follow these simple rules:
  * **Objects** evaluate to **true**.
  * **Undefined** evaluates to **false**.
  * **Null** evaluates to **false**.
  * **Booleans** evaluate to **the value of the boolean**.
  * **Numbers** evaluate to **false** if **+0, -0, or NaN**, otherwise **true**.
  * **Strings** evaluate to **false** if an empty string `''`, otherwise **true**.

```javascript
if([0]){
  // An array is an object, objects evaluate to true
}
```

Always use shortcuts!

```javascript
// bad
if(name !== ''){
  // do something
}

// good
if(name){
  // do something
}

// bad
if(collection.length > 0){
  // do something
}

// good
if(collection.length){
  // do something
}
```

Use ternary notation whenever possible.
```javascript
// bad
var direction;

if(x < 200){
  direction = 1;
}
else{
  direction = -1;
}

// good
var direction = x < 200 ? 1 : -1;
```
---
####Curly Braces (optional)
  * Always start your braces on the same line, and end them on their own line.
  * Nice and tight - No spaces before or after parentheses, or when using if...else statements.
 
```javascript
// bad, but optional
function something () {
  // do something
}

// bad, but optional
function something() {
  // do something
}

// good
function something(){
  // do something
}

// good
var something = function(){
  // do something
};


// bad
if (something) {
 // do something
} else {
 // do something else
}

// good
if(something){
  // do something
}
else{
  // do something else
}


// good
if(something){
  // do something
}
else if(something){
  // do something
}
else{
 // do something else
}


// good
for(key in object){
  // do something for each
}

// good
while(--i){
  // do something for each
}
```

---

###Functions

* Functions should be declared before they are used. This helps make it clear what variables are included in its scope. 
* Function arguments should be listed on the same line.
* No spaces before or after arguments list - inside and out.
* Never use `arguments` as a parameter, this will take precedence over the provided scoped arguments object.
* Inner functions should follow the `var` statement - anonymous or named function expressions.
* Using named function expressions is helpful for stack traces.
* Never declare a function in a non-function block (**if**, **while**, etc). 

**Examples**
```javascript
// bad
function something ( config, show ) {
  // do something
}

// good
function something(config, show){
  // do something
}
```
Example of using inner functions:

```javascript
// bad
if(something){
  function recursive(){
    // do something
  }
}

// good
if(something){
  // anonymous function expression
  var recursive = function(config, deep){
    // do something
  };
}

// good
if(something){
  // named function expression
  var recursive = function recursive(config, deep){
    // do something
  };
}
```

Example of function naming for stack traces:
```javascript
// bad
var log = function(msg){
  console.log(msg);
};

// good
var log = function log(msg){
  console.log(msg);
};
```

####Closures

Closures are one of JavaScripts more powerful and overlooked features. However, remember that a closure keeps a 
pointer to its enclosing scope. As a result, attaching a closure to a DOM element can create a circular reference and 
thus, a memory leak.

**Example**

```javascript
// bad
function foo(element, a, b){
  element.onclick = function(){ 
    // uses a and b
  };
}
```

The above closure keeps a reference to `element`, `a`, and `b` even if it never uses element. Since 
`element` also keeps a reference to the closure, we have a cycle that won't be cleaned up by garbage collection. In 
these situations, the code can be structured as follows:

```javascript
// good
function foo(element, a, b){
  element.onclick = bar(a, b);
}

function bar(a, b){
  return function(){ 
    // uses a and b 
  };
}

// good
function foo(element, a, b){
  var bar = function(a, b){
    // uses a and b 
  };
  
  element.onclick = bar(a, b);
}

```
---

####Method & Property Definitions

While there are several ways to attach methods and properties to an object created via "new".

The preferred style for methods is:
```javascript
Foo.prototype.bar = function(){
  // do something
};
```
The preferred style for other properties:

```javascript
/** 
 * @constructor 
 */
function Foo(){
  // initialize the field in the constructor
  this.bar = value;
}
```
Or, you can use an extend method to create a singleton for a more structured presentation.

```javascript

/** 
 * @constructor 
 */
function Foo(){
  // initialize the field in the constructor
  this.bar = value;
  this.init();
}

// extend Foo.prototype
extend(Foo.prototype, {
  init: function(){
    return this.bar;
  }
});
```

**Why?**
Current JavaScript engines optimize based on the "shape" of an object, [adding a property to an object (including overriding a value set on the prototype) changes the shape and can degrade performance](https://developers.google.com/v8/design#prop_access).

---

###Naming Convention

* Be descriptive with your naming. 
* Avoid single letter names. 
* Use **camelCase** when naming objects, functions, and instances.
* Use **PascalCase** when naming constructors or classes.
* Use a leading underscore `_` when defining private properties.
* Use `self` or `scope` when referencing `this`.

```javascript
// bad
function q(){
  // do something
}

// good
function query(){
  // do something
}

// bad
var ObJ3CtZ = {};

var this_is_my_object = {};

var this-is-my-object = {};

var u = new user({
  name: 'Kergio Hwanberg'
});

// good
var myObject = {};

function myFunction(){

};

var user = new User({
  name: 'Kergio Hwanberg'
});
```

Examples of using PascalCase:
```javascript
// bad
function user(options) {
  this.name = options.name;
}

// good
function User(options) {
  this.name = options.name;
}

// bad
var good = new User({
  name: 'yup'
});

// good
var bad = new user({
  name: 'nope'
});
```

Example of using leading underscore:
```javascript
// bad
this.__firstName__ = 'Kergio';
this.firstName_ = 'Kergio';

// good
this._firstName = 'Kergio';
```
---

###Native Functions

---

###Objects
* Use literal syntax `{}` instead of `new Object()` for initialization.
* Single space between braces for objects declared on a single line.
* Object properties should always have their own line.
* Try to always list properties in alphabetical order.
* Always inlcude a space between the colon and property value.
* Use single quotes when defining property values.
* Never use reserved words as keys.

**Example**

```javascript
// initializer - bad
var person = new Object();

// initializer - good
var person = {};

// spacing for objects defined on a single line
var obj = { a: 1, b: 2, c: 3 };

// ordered alphabetically
var position = {
  bottom: 0,
  left: 0,
  right: 0,
  top: 0
};

// alignment - bad
var attr = {
  hair:   'Blonde',
  jacket: 'Volcom',
  shoes:  'Converse'
};

// alignment - good
var attr = {
  hair: 'Blonde',
  jacket: 'Volcom',
  shoes: 'Converse'
};

// reserved words - bad
var alias = {
  default: { 
    name: 'hubot' 
  },
  private: true
};

// reserved words - good
var alias = {
  defaults: { 
    name: 'hubot' 
  },
  hidden: true
};
```

Using reserved words can cause compile issues with certain browsers, specficially IE. Using 
readable synonyms in place of reserved words is good practice. For a list of all reserved 
words visit the [MDN reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Reserved_Words). 


```javascript
// bad
var notification = {
  class: 'error'
};

// bad
var notification = {
  klass: 'error'
};

// good
var notification = {
  type: 'error'
};
```
---

####Notation
* Use dot notation when accessing properties.
* Use bracket notation `[]` when accessing properties with a variable.

Example of using dot notation:
```javascript
var nikola = {
  born: 1856,
  died: 1943,
  inventor: true,
  name: 'Nikola Telsa'
};

// bad
var isInventor = nikola['inventor'];

// good
var isInventor = nikola.inventor;
```

Example of using brack notation:

```javascript
var nikola = {
  born: 1856,
  died: 1943,
  inventor: true,
  name: 'Nikola Telsa'
};

function getProperty(prop){
  return nikola[prop];
}

var isInventor = getProperty('inventor');

```

---

###Semicolons
JavaScript allows any expression to be used as a statement. This can mask some errors, particularly in the presence of semicolon insertion. The only 
expressions that should be used as statements are assignments and invocations.

#####Problem
There are a couple places where missing semicolons are particularly dangerous:

```javascript
// example 1
MyClass.prototype.myMethod = function(){
  return 42;
}  // no semicolon here

(function(){
  // some initialization code wrapped in a closure to create a scope for locals
})();

var x = {
  'a': 1,
  'b': 2
}  // no semicolon here

var fruits = ['apples', 'bananas', 'oranges']  // no semicolon here

// example 2 - conditional execution a la bash
-1 == resultOfOperation() || die();
```

####Result
1. JavaScript error - first the function returning 42 is called with the second function as a parameter, then the number 42 is "called" resulting in an error.
2. ``die`` is always called since the array minus 1 is NaN which is never equal to anything (not even if resultOfOperation() returns NaN) and `fruits` gets assigned the result of `die()`.

>"Relying on implicit insertion can cause subtle, hard to debug problems. Don't do it. You're better than that." - Google

####Solution
  * Always use semicolons at the end of every simple statement.
  * An assignment statement which is assigning a function literal (function expression) or object literal is still an assignment statement and must end with a semicolon. 

---

###Variables
All variables should be declared before use, and placed at the top of the function. Only a single 
declaration is needed for all function variables. Use of global variables should be minimal, if ever, and 
avoided to prevent polluting the global namespace. 

#####Problem
When you fail to specify `var`, the variable gets placed in the global context, potentially clobbering existing values. 
Also, if there's no declaration, it's hard to tell in what scope a variable lives.

#####Solution
* Declare variables with `var`.
* Define all variables at the top of the function.
* List variables in alphabetical order.
* Give each variable, and comment its own line.
* Indentation should always match that of the first letter, of the first variable.
* Use camelCase instead of underscores.
* Names should be meaningful.

**Examples**
```javascript
var hat,
    // example comment
    pants, 
    shirt, 
    shoes;

// single-line variable blocks are allowed when they fit on a line
var hat, pants, shirt, shoes;
````

You may also group/order function expressions and remnant variables independently.

```javascript
var hat = function(){
      // ...
    },
    shoes = function(){
      // ...
    },
    pants, shirt;
````
---

###Types

---

###Authors
@gundla