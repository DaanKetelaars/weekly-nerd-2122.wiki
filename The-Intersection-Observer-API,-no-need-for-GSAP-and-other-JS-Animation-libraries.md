# The Intersection Observer API, no need for GSAP and other JS Animation libraries.
The Intersection Observer API observes the “intersection” (what’s passing across) of an element through one of its ancestor elements or the area on screen where the page is visible (also know as the viewport).

**More info about the Intersection Observer API.**
https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API


## More about The Intersection Observer API
First of all, I will shorten it’s name a bit from now on to IOA. Saves you reading and me typing. Above I already explained a bit about the IOA and what it can do. The IOA checks if something left the viewport, shows up in the viewport or how long it’s been since it came in to the viewport. That’s why you can use the IOA to create some cool scroll based animations. 

So, let’s talk code. How do you setup this IOA? Well the first thing you do is create a constructor. The constructor takes in 2 parameters. The first one being the callback function that’s executed once the IOA notices an intersection and has asynchronously delivered some data about that intersection.

The second parameter is options. This is an object with information to define what’s going to be the “intersection”. You may want to know when an element is fully visible, in the options parameter you can define this. 

**Options has 3 properties:**
- Root: the ancestor element/viewport that the observed element will intersect.
- RootMargin: This will add margin to the root element. You can shrink or grow the root element’s area to watch out for the intersection.
- Threshold: This is an array of values (between 0 and 0.1), each representing the distance an element has intersected into or crossed over in the root at which the callback is to be triggered.

```js
let observer = new IntersectionObserver(callback, options);
```

To deal with every intersection you create a function. That will look something like this. In this function you pass 2 parameters. A set of entries carrying the information about each intersection and the observer itself. You can filter those entries and loop through them so you can deal with the intersection entries that we need. 

```js
let observer = new IntersectionObserver(
(entries, observer) => { 
  entries.forEach(entry => {
    /* Here's where we deal with every intersection */
  });
},
```

As you can see we don’t need much code to setup our IOA. The only thing is understanding what’s happening. This might be challenging at times. Personally I really liked the explanation from CSS tricks. I actually used some of their instructions in this article. Why? Well they explain it very well, so that you can actually understand what’s going on.

**read the article here:** https://css-tricks.com/a-few-functional-uses-for-intersection-observer-to-know-when-an-element-is-in-view/


## Own example
I recently used the IOA for a project myself. I will quickly show you the code an explain a bit about it. As I said above the IOA is good for scroll based animations. I used the IOA for scroll based IOA in this example. But you can use the IOA for something like lazy loading as well. A very handy trick to build a better optimizable website.


Let’s see what happens here. I firstly select the elements I want to observe. After that I have an object with my options. Those options are connected in the observer constructor I wrote about. I use the entry function to filter and loop through my elements. Adding a class when they come into the viewport. I set my root to null. Now my elements will focus on the root of the whole viewport. So when they are fully in view the class will be added. It’s not much code and I can keep adding elements to this. 
```js
let observedElements = document.querySelectorAll('.article-img, h2, h4'); // Define the elements you want to initiate an action on

const options = { //define your options
    root: null, // Null = based on viewport
    rootMargin: "0px", // Margin for root if desired
    treshold: 0.5
}

const inViewCallback = entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) { // define the event/property you want to use
            entry.target.classList.add('inview');
            //do something with the element
        }
    });
}
let observer = new IntersectionObserver(inViewCallback, options); // create a new instance using our callback which contains our elements and actions, using the options we defined

observedElements.forEach(element => {
    observer.observe(element) // run the observer 
});
```js