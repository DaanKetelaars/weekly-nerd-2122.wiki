# TypeScript, the superset of JavaScript
“TypeScript is JavaScript with syntax for types”. TypeScript, it’s all around you if you develop in JavaScript. In this article I will do some research on this highly popular programming language.


Some handy articles and information if you want to learn more about TypeScript.
<br/>
**TS Docs:** https://www.typescriptlang.org/<br/>
**More about TS:** https://www.typescriptlang.org/<br/>



## What is typescript?
TypeScript is a superset of JavaScript. It is mainly focused on application-scale development. TypeScript is a strongly typed, object oriented and compiled language. It’s designed by Andres Hejlsberg at Microsoft. Anders is also know of one of the designers of C#. TypeScript is also a set of tools and not only a programming language. In other words, TypeScript is JavaScript plus some additional features. The syntax also might differ a little bit.



## Why TypeScript? 
Well, why should you use TypeScript? Well every job offer asks for it, so that might be an option to learn it. But the real reason is that like other counterparts (CoffeeScript & Dart), TS is easier to learn and use. Coffee & Dart are new languages and require language-specific execution environment. Below are some more reasons why you could switch too TS.

## Features
What are some key features of TypeScript and why it makes this language so powerful?

- TypeScript is just JavaScript
    - TypeScript doesn’t need a big learning curve, cause it’s based on JavaScript. It’s actually a more intelligent version of JavaScript. Like I said small things might be different from your regular JS code. But every good JS developer will be able to jump to TS without any big problems. In the end TS also compiles its code back to JS. So it starts with JS and ends in JS.
- TypeScript can run on any device or browser that runs JS. 
- TypeScript compilation. Normally you write your JS code and test it out to then find bugs. You will then search for these bugs (sometimes for hours and notice you where missing a semicolon). Well TS helps you with this. While coding TS helps you find errors and tells you what’s wrong. This speeds up your work progress massively. This also one of the key features of TS. In this way you can remove bugs before deployment or without leaving your programming software.
- TypeScript offers some great little features to write code quicker and cleaner. (example will be shown down below).

## TypeScript example
I will show some basic examples of TypeScript and explain a bit about the code that’s show below. In the following code below I will show you how to add types to variables.

As you can see with TS you can add a type to your variable. TS will now know that the specific variable can only be a number or only be a string. Very neat if you want to use the variable somewhere else or set a fixed type. Also the || operator from JS is now just one |. A tip, we got from Label A. If you can’t find a TS error within 10 minutes, add the any type to a variable. TS will not see this as an error. Types is a good start in TS, they give you more reuasbility.  From this example you can see that TS is a good tool. Especially if you work on bigger projects and in teams. Less code and more options. 
```ts
  // number
  let a = number;

  // string
  let b = string;

  // boolean
  let c = boolean;

  // Array of strings (using the [] syntax)
  let d = string[];

  // Object with properties 'id' that is of type number and 'name' that is a value of type string
  let e = {id: string; name: string};

  // string OR number
  let f = string | number;
```