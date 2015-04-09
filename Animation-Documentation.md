## Animation Documentation
- - -

## Properties
Properties are the elements of an object that will change over time. Below are the properties you can animate within CSS. It is recommended to use the most performant properties first. If the effect cannot be achieved, use the general list of properties as a fall back if the effect cannot be achieved using those.

**Most Performant Properties**

* Position: `transform: translate(npx,npx);`
* Scale: `transform: scale(n);`
* Rotation: `transform: rotate(ndeg);`
* Opacity: `opacity: 0...1;`

More Information about why these are performant see [this blog post.](http://www.html5rocks.com/en/tutorials/speed/high-performance-animations/)

General list of the other properties you can animate:
- `background-color`
- `border-width`
- `clip`
- `font-size`
- `left`
- `margin`
- `min-height`
- `outline-color`
- `padding`
- `text-shadow`
- `visibility`
- `z-index`
- `background-position`
- `border-spacing`
- `color`
- `font-weight`
- `letter-spacing`
- `max-height`
- `min-width`
- `outline-offset`
- `right`
- `top`
- `width`
- `border-color`
- `bottom`
- `crop`
- `height`
- `line-height`
- `max-width`
- `opacity`
- `outline-width`
- `text-indent`
- `vertical-align`
- `word-spacing`

Great example of all the different properties that can be animated [here.](http://leaverou.github.io/animatable/)


### Single Property Animations
---
When animating only a single property one should follow the guidelines below. 

![Single-Attribute](images/motion/examples/Single_Attribute-1.gif)

	//box class
	.single-attribute {
		animation: single-attribute 1s $ibm-bouncein;
	}
	
	//keyframes for animation
	@keyframes single-attribute {
	  0% {
	  	transform: scale(0);
	  }
	  100% {
	  	transform: scale(1);
	  }
	}
	

**Easing Curves**

* Add bounces eases - this add the snap in factor that is lost if you don’t use two properties.
* Snappy Bounces not physics based bouncing.
	* Use of Easing Curves:
		* Entrances = `$bounce-in` (Fast to Slow) 
		* Exits = `$bounce-out` (Slow to Fast)
		* Interactive Elements = `$bounce-in-out`

### Multiple Property Animations
---
Mutliple property animations are animations where multiple properties are being animated together. With multiple property animations there are two diretions on can take. Direction 1 - Start one property alone then animate the additional properties. Direction 2 - Both Properties start at the same time then one property ends before the other. Don’t start AND stop multiple properties at the same time. Choose one or the other.

**Direction 1**
Start one property alone then animate the additional properties.

![Direction-1](images/motion/examples/Option-A.gif)

	//box class
	.animation-a {
		animation: animation-a 1s $ibm-snapin;
		transform-origin: 0% 100%;
	}
	
	//keyframes for animation
	@keyframes animation-a {
	  0% {
	    transform: scale(0 , 0);
	  }
	  50% {
	    transform: scale(.5 , 0);
	  }
	  100% {
	    transform: scale(1 , 1);
	  }
	}

**Direction 2**
Both Properties start at the same time then one property ends before the other.


![Direction-2](images/motion/examples/Option-B.gif)

	//box class
	.animation-b {
	  	animation: animation-b 1s $ibm-snapin;
	 	transform-origin: 0% 100%;
	}
	
	//keyframes for animation
	@keyframes animation-b {
	  0% {
	    transform: scale(0 , 0);
	  }
	  30% {
	    transform: scale(.2 , 0);
	  }
	  80% {
	    transform: scaleY(.5);
	  }
	  100% {
	    transform: scale(1 , 1);
	  }
	}


**Easing Curves**
* Use of Easing Curves: 
	* Entrances = `$snap-in` (Fast to Slow) 
	* Exits = `$snap-out` (Slow to Fast)
	* Interactive Elements = `$snap-in-out`


## Singular vs. Sequence of Actions
--- 
Within UI there are instances where only one element moves vs. multiple elements a sequence of elements. Below are the guidelines for those instances.


### Singular Action

A Singular action animation is when you animate only one element on the screen & does not contain complementary elements.

![Option-B](images/motion/examples/Option-B.gif)

### Sequence of Actions

A Sequence of actions animation is where you have multiple elements typically a Primary Action then a Secondary action which complements the Primary.

![sequence-of-actions](images/motion/examples/secondary-action.gif)_

In the example above, the text animations and delay enhance by following the lead of the primary action (scaling of the box).

#### Things to consider with Sequence of Actions:

 * Choreography: - Elements should have coordinate within hierarchy.

### Delays

Delays need to be consistent - needs to have the same rate across.

** How to code delays.

## Animation Resources
- - -

## Implementation

All of the animations live within an animation map. It looks a bit like this:

```
$animations: (
  'fade-in': (
    0%: (
      opacity: 0
    ),
    100%: (
      opacity: 1
    )
  ),
  'slide-in--left' : (
    0%: (
      transform: translateY(-100%)
    ),
    100%: (
      transform: translateY(0)
    )
  ),
  'slide-in--right' : (
    0%: (
      transform: translateY(100%)
    ),
    100%: (
      transform: translateY(0)
    )
  )
);
```

The format of the map is (with everything between `<>` being variable:

```
$animations: (
  '<animation name>': (
    <keyframe%>: (
      <property>: <value>;
    ),
    <keyframe%>: (
      <property>: <value>;
    )
  )
);

In order to use any of these animations in your product, we've implemented an animate Sass mixin. All you could need to do is include the animation on the element. You do this with the following syntax: `@include animate(<animation name>, <duration>, <timing function>). If you do not specify the duration and timing function, we have included the default values of `2s` and `ease-in`.

For example, you can implement `@include animate(fade-in);` or `@include animate(fade-in, 3s, $ibm-snapin);`.

The current timing animations provided are:

  - fade-in
  - slide-in--left
  - slide-in--right

## Timing Functions

The current timing functions provided are:

  - ease-in
  - ease-out
  - bounce-out
  - bounce-in
  - bounce-in-out
  - snap-in
  - snap-out
  - snap-in-out

(explanation about timing functions?)


[Debugging Chrome Animations](http://valhead.com/2015/01/06/quick-tip-chrome-animation-controls/)
