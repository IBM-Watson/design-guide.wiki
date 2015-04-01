# Animation Guidelines

Motion is a fundamental element of user experience design because it demonstrates the emotional quality and vitality of the product. It gives non-verbal communication to the user and is the body language of a product. Within software, motion is conveyed through the process of _animation_ – "the illusion of movement through a sequence of images."

Motion design enhances communication throughout the design process, from the rapid prototyping of scenarios and interfaces to delivering final coded interface animations. This document will walk you through our methodologies and our process of creating animation for IBM software products.


## Best Practices

The best practices of animation are directly correlated to the [IBM Design Language - Information Architecture Guidelines](http://www.ibm.com/design/language/framework/interaction/information-architecture.shtml) 

* **Clarity** - The transition of states should be clear to the user, avoid abrupt choppy transitions.
* **Structure** - Animation should move information based on user needs and behaviors.
* **Wayfinding** - Animation should provide a sense of direction and orient a user in space.
* **Consistency** -  Animation should be uniform within a mental model.
* **Reduction** - Animation should be reduced to movements that are vital for the user.
* **Correlation** - Animation provides parallel information to users, if items relate they should feel that way through animation.

## Metaphor

The metaphor for animation comes from the IBM Design Language metaphor of elegant machine motion. Which consists of very quick movements with strong easing at the beginning and/or end of the animation with subtle offsets.

## Principles

The principles below are the foundation of IBM Design's animation system for software products. These principles shape the way animations are designed.

*Insert Animation*
#### Efficient
* Moves with maximum precision and productivity
* *It moves to the point and quickly.*
* *Technical: Properties and Time*

*Insert Animation*
#### Graceful
* Moves with elegant rhyme and rhythm
* *Delays are constant across similar content.*
* *Technical: Easing & Delays*

## Foundations of Motion

The foundations of motion are concepts that drive the creation of interface animation.

*Insert Animation*
#### Timing

Use the appropriate speed when elements move, appear, or disappear. Movement that is too fast causes confusion, and movement that is too slow causes irritation people. Timing is crucial to convey the intent of the interface to users.

*Insert Animation*
#### Easing

Movement never stops and starts all at once. Everything has a natural acceleration and deceleration, also known as “slow in” and “slow out.” Even machine movements obey this rule. Using it will make movements feel natural and fluid, but ignoring it will make your interfaces feel cold and mechanical. For example, mobile apps often use easing when scrolling through lists to make it appear as though the scroll movement is governed by inertia.

*See Animation Guidelines Documentation for the use of proper easing curves.*

*Insert Animation*
#### Hierarchy

A motion hierarchy helps to create a path, or motion layout, of the information on the screen, allowing the eye to focus on what’s important. The emphasis of motion should reflect the interactive intentions of the screen. Big, swift movements are more noticeable than small, slow movements. Don’t emphasize elements that are unimportant to the user. Motion should always support an interaction and never supersede it.


## Motion Building Blocks

Motion building blocks are the properties that can be used to animate. These properties can be used alone or combined to create animations.

* **Position**
    * X
    * Y
    * Z - Depth
* **Scale**
* **Rotate**
* **Opacity**

*Single & Sequence of Actions* - Combining these building blocks


## Common Movements

The common movements are animations seen frequently within software products. The following examples show how the metaphor, principles, foundations and building blocks can be used to create IBM Design motion.

*Insert Animated Examples - showing how building blocks are used within examples*

## Real World Examples

*Insert Animation being use in IBM applications*

## How to Prototype Animation
To implement animation within the design process, here are some methods that can be used at different stages of the process.

#### Design the In-betweens
_In-betweens_ are the states that live between two wireframe screens. Think about the motion that happens here as a “hero shot." _In-betweens_  are primary visual signal that informs the user about what is happening within the interface. When designing “hero shots” in the in-betweens, these are questions to ask yourself:
* What are the similar elements between the screens and how do they change?
* Does this add value to the interaction?

#### Tools
Listed below are a few common tools used to prototype animation for interfaces.
 
* **Sketching (Low-Fidelity - Low Interaction)**
    * Animation can be prototyped as soon as you have sketches of an interface. Sketching in-betweens can provide an idea of how the interface will transition from one state to the other.
* **Keynote (Mid-Fidelity - Medium Interaction)**
    * Keynote creates mid-fidelity animations by using "magic move" and other built-in animation effects. With Keynote one can begin to prototype and refine the movement and timing of animations at an early stage.
* **Axure (Mid-Fidelity - Medium Interaction)**
    * Axure creates mid-fidelity animations by using built-in animation effects. Similar to Keynote, the timing of animations can be refined.
* **After Effects (High-Fidelity - Low Interaction)** 
    * After Effects can create high-fidelity animations with no interaction. It is great for showing a high fidelity concepts, it can create animations that might not be feasible when it comes to production.
* **CSS (High-Fidelity - High Interaction)**
    * CSS can create high fidelity animations with production ready interaction. CSS is great for both the prototyping and production of animations, which makes it a good tool for many steps in the process.

#### Process
1. Design Animation
2. Prototype
3. Test Animation
4. Refine
