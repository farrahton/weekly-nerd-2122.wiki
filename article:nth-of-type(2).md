# :sparkles: MakingCode_your_own
 
As everyone in the minor knows by now: I only started coding at the begging of this minor. Therefore, I was kind dependent on the people around me with trying to learn the language. I noticed every time I asked a different person for help, they showed me code that was setup differently. Everyone has a different approach to coding, there's not just one way to do it. Only now at the near end of this minor I'm finding my own coding style. Since there are also different coding conventions at different companies, I thought it would be nice for beginners like myself to go through the things that can be personalised. 
 

**Why is coding style a thing?**


A lot of the stylistic choices you make are just that: stylistic. They almost never affect the outcome of your code. However, it’s important for developers themselves as well as for other developers. Reading code that uses multiple approaches/stylistic choices at the same time can make it hard to read and understand. inconsistencies can even make someone think it’s a different variable entirely. Good to know it that some choices can also depend on the language you’re writing. Things you prefer in CSS can be different in JavaScript. Above all, it’s very necessary for companies to all be on the same page about the coding conventions. This way a code that was written by 15 developers can look like it was written by just one.
 


**A sensitive case**


This includes classes, variables and functions. There are a bunch of ways to name these things, which can be a hot topic of discussion. To name a few that exist: snake_case, SNAKE_CASE (All Caps), camelCase, PascalCase and kebab-case. People (should) have a strong preference for one of these types and sometimes can’t get a grasp of understanding why someone wouldn’t agree with them. I myself thought of a new one: xHabboxCase. You put an x between the words and choose just if you would like it to be with or without cases. But back to the point. It’s kind of necessary to pick just one of the case types. 




This would be considered bad:
```js 
function exampleFunction() {
  document.getElementById("demo").innerHTML = "Hello World!"
}
 
Function another_example() {
  document.getElementById("demo").innerHTML = "Hello You!"
}
```

This is one of the good ways:
```js
function example_function () {
  document.getElementById("demo").innerHTML = "Hello World!";
}
 
Function another_example () {
  document.getElementById("demo").innerHTML = "Hello You!";
}
````
 
I will admit that this one was just a stylistic thing that where I just followed the lead of a tutorial or example. Later on in the minor I started picking my own style, although it wasn’t the one I came up with myself. Of course, it’s also important when putting a name together in one of the ways that the name makes sense, which brings me to my next point.
 


**Just name it (Proper naming of variables and functions)**


When naming things, you must be specific. There are lots of ways to do this, but an example could be BEM. BEM stands for Block: the outermost parent element of the component, Element: inside of the component may be one or more children, and modifier: either a block or element may have a variation signified by a modifier. 
 
````
/* Block component */
.btn {}
 
/* Element that depends upon the block */ 
.btn__price {}
 
/* Modifier that changes the style of the block */
.btn--orange {} 
.btn--big {}
````
 
This is one way of organizing your code with proper naming. Other ways to organize your code is to put the same type of code together. So, for example in JavaScript you put all the event listeners together, functions somewhere else together, all the variables on top of the page and socket events as a group together elsewhere. Or you can choose to put everything together based on the HTML, for example everything that has to do with a specific section you put together. As always be consistent, so when another developer reads your code, they know where to find something after a glance. Modules are also a really nice way to organize your Javascript. A module in JavaScript is just a file containing related code. In JavaScript, we use the import and export keywords to share and receive functionalities respectively across different modules. The export keyword is used to make a variable, function, class or object accessible to other modules.
 


A few examples of organizing your CSS
 


* Properties that are related to each other with some things even on the same line.

```
.class_name {
top: 1em; bottom: 1em;
position: absolute;
 
background-image: url(file.svg);
background-size: cover;
 
font-family: 'Nunito';
font-weight: 700;
}
```
 
* Alphabetizing the properties.

```
.class_name {
background-image: url(file.svg);
background-size: cover;
bottom: 1em;
font-family: 'Nunito';
font-weight: 700;
position: absolute;
top: 1em;
}
```
* Everything on one line
```
h2 { background-color: black; color: white; }       
```
  

 
**;  in JavaScript**


I’m going to be honest this one especially was confusing to me in the beginning. I thought it was mandatory to put it after every sentence in a function but apparently, they’re not. Automatic Semicolon Insertion (ASI) process adds semicolons where necessary. It works 99% of the time, because in just a few situations you do need to use a semicolon.
 


**Commit-ment issues**


Even your commits can have a specific style. If you’re very visual and love emojis then you will most likely love gitmoji.dev to use in your commits. Especially when working in a group together it can be useful to go back to a previous version of the project where a bug for example didn’t exist yet or an added feature that you want to get rid of. 
 
I wrote this article because the more I coded the more I noticed I was inconsistent in these things. Lots of times I just went with the way the google answer on my question was put together, because I thought it was about making the code work. During this search for a bunch of things that are up to you I realised that’s definitely not the case. There are a few more things that are up to the coder, like white space, indentation and which use of the apostrophes, but the ones I mentioned are less obvious to noobs like me.  
 
<details>
<summary>Sources </summary>

https://www.freecodecamp.org/news/javascript-modules-explained-with-examples/#:~:text=A%20module%20in%20JavaScript%20is,object%20accessible%20to%20other%20modules 
 


https://sparkbox.com/foundry/bem_by_example#:~:text=BEM%20(which%20stands%20for%20Block,read%2C%20understand%2C%20and%20scale 
</details>