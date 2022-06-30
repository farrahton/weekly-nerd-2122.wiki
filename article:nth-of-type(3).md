# Article nth of type(3) CSS To The Rescue   CSS solutions for JavaScript problems

**Why use CSS instead of JavaScript**

CSS parses and renders faster than JavaScript. Above all, it fails in a way that's more graceful and forgiving than JavaScript. If you use something that is unsupported in the browser or mistype a property it's totally okay, because the browser just skips over it. With JavaScript on the other hand the whole page can be brought to a stop, because of one tiny error or typo. Based on this alone it's easy to say you should always use CSS instead of JavaScript if it's possible.


**Truncate text**

Sometimes titles or preview text can become too long for it to still look pretty/responsive. With a function where you check the length of the string and if it's above a number <code>n</code>you slice it and add three dots to the clipped string. 

A plain example:

```js
function truncate(str, n){
  return (str.length > n) ? str.substr(0, n-1) + '&hellip;' : str;
}
```

But with just two CSS properties you can gracefully cut off words without JavaScript. Text-overflow, which is 100% supported in modern browsers controls how code handles where text must be cut when you're only using a single line like in titles. The use elipsis is used to get the three dots and the other two properties are required for it to work.

```css
.card_title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

For longer paragraphs you are working with multi-line text. With the line-clamp property you can adjust the number of lines you want to show (be aware not the number of characters). Roughly 95% of browsers support this property by using the prefix -webkit- In this example we want 4 lines.

```css
.card_paragraph {
  overflow: hidden;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 4;
}
```

**Dark mode**

Whereas you would have chosen to just toggle with classlists for a dark and light mode in which you change the colors for example.

```js
function myFunction() {
  var element = document.body;
  element.classList.toggle("dark-mode");
}
```

It is way easier to use the new progressive enhancement <code>prefers-color-scheme</code>, which lets us detect whether the user has dark mode enabled with a media query. Just like prefers-reduced-motion.

```css 
@media (prefers-color-scheme: dark) {

}
```

In combination with custom properties, you can easily change the colors, brightness of images etc. for a dark mode version. 

**Empty**

Think of things like profile pictures or paragraphs that are created by users with prismic for example. When someone does not write anything in the element you don't want there to be a bunch of unnecessary white space border or something similar to show up. For this you could write an if else in JavaScript and delete the element when there's no content, but there's a CSS solution that's just one line.

```css
section:empty {
    display: none;
}
```

Watch out tho, because a small thing like a space in the HTML element can cause the :empty not to work. 

https://www.youtube.com/watch?v=yyPteFyZsCE

**Alternating list items**

Imagine you want one list item to be on the left side and the next one on the right side then the following on the left side again and so forth. You could tackle this with JavaScript by adding classes for the left side and classes for the right side. However, a much better approach is one with CSS. The <code>:nth-child</code> selector is pretty well known. You can add odd and even in this. It would look something like this:

```css
li:nth-child(odd) {
    align-self: flex-start;
}

li:nth-child(even) {
    align-self: flex-end;
}
```

A change in layout should not require a change in markup is wat Amit Sheen would say.

**Resizing**

You can resize pretty much all elements like you can resize the textarea tag. This is done with the CSS property resize, which be default is set to none. To make an element resizable you only need to change it to something like:

```css
.card { 
    resize: vertical;
}
```

Other valid values are horizontal and both.

On https://www.delftstack.com/howto/javascript/resizable-element-in-javascript/ you can find a way someone would do achieve resizable elements with JavaScript. 


**Sticky situations**

Creating a parallax scroll might seem like an advanced thing to do for beginners. But creating an effect where elements slide in or out of view on scroll can be done with just CSS. With JavaScript it would look something like this:

```js
window.addEventListener("scroll", function() {
  const distance = window.scrollX;
  document.querySelector("header").style.transform = `translateX(${distance *
    1}px)`
  document.querySelector(
    ".container"
  ).style.transform = `translateX(${distance * 0.3}px)`;
  setTimeout(() => {
    document.querySelector("article .image").classList.add("animate_me")
  }, 400);
})
```

For this you style things based on the distance of the users scroll. You could establish that his requires more math for the computer. With position sticky it's way quicker. Using z-index you can put an element underneath another element. To avoid overlapping during the scroll you position it for example with a right margin. 

```css
article  {
  background-image: linear-gradient(
    to right,
    transparent 50px,
    #F5A623 50px,
    #F5A623 calc(100% - 50px),
    transparent 0
  );
}

.title,
.image  {
  position: sticky;
  position: -webkit-sticky;
  z-index: -1;
  width: 50px;
}

.title  {
  left: 20px;
  margin-right: 52px;
}

.image  {
  left: 150px;
}
```

These were a few examples there are certainly a lot more with all the great things CSS has like :target, :only-child, @supports etc. So next time you're Googling a problem definitelly put how to do it with CSS in the searchbar, because there are lots of cases where it can be done with CSS. Be cautious though and do some research to see if the CSS approach is still accesible, because for example a CSS-onlu expand/collapse navigation menu is not.



<details>
<summary> Sources </summary>
https://www.youtube.com/shorts/3CgYZCCNqpI 

https://css-tricks.com/dark-modes-with-css/

https://www.w3schools.com/howto/howto_js_toggle_dark_mode.asp 

https://www.youtube.com/watch?v=__Thf_Wo-oA

https://developer.mozilla.org/en-US/docs/Web/CSS/resize

https://www.diogorodrigues.dev/blog/6-powerful-css-techniques-you-can-use-instead-javascript

https://gomakethings.com/when-to-use-css-vs.-javascript/#:~:text=If%20something%20I%20want%20to,makes%20it%20so%20damn%20easy) 

https://stackoverflow.com/questions/1199352/smart-way-to-truncate-long-strings 

https://dev.to/ibrahima92/make-a-parallax-effect-with-10-lines-of-javascript-3hia

https://css-tricks.com/creating-sliding-effects-using-sticky-positioning/

https://gomakethings.com/when-to-use-css-vs.-javascript/#:~:text=If%20something%20I%20want%20to,makes%20it%20so%20damn%20easy)

</details>