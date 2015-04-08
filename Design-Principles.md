# Design Principles
Watson design principles are actionable guidelines that inform the design and development of cognitive software products, in order to provide consistently excellent experiences for users. They are meant to be applied in conjunction with the IBM Design Language best practices and principles. These design principles are explicitly related to Watson, but some principles may not apply to every use case.  

---

### Introduce Cognitive
#### Give first-time users a set of "cognitive training wheels," then continue to provide unobtrusive support as needed.   

---

![p1-01](https://cloud.githubusercontent.com/assets/9341504/7052399/ff704ac4-ddf3-11e4-816b-c9e1d5ac90c2.png)
Clarify Watson’s capabilities with hierarchy, copy, and interactions to help set appropriate user expectations.

Example: Clarify with content  
_1. “Remember that Chef Watson eats data, not real food. Use your own judgment when preparing these dishes.”_

---

![p1-02](https://cloud.githubusercontent.com/assets/9341504/7052401/ff70f474-ddf3-11e4-8620-4abe5346e3ca.png)
Educate the user throughout the experience without interrupting their workflow.  

Example: Empty states  
_1. “You still need to complete an action to see results.”_

---

![p1-03](https://cloud.githubusercontent.com/assets/9341504/7052402/ff71a252-ddf3-11e4-86b5-6df1377846a9.png)
Integrate additional explanation into the visual hierarchy as a secondary focus so that it doesn’t get in the way of more experienced users.

Example: Place helper text in a sidebar  
_1. “Did you know?...”_

---

![p1-04](https://cloud.githubusercontent.com/assets/9341504/7052400/ff70d930-ddf3-11e4-803a-ee8d6484b2df.png)
Provide intelligent defaults and positive feedback to reinforce cognitive behaviors and gradually adjust the user’s habits.

Example: Set intelligent defaults  
_1. Based on the input data, this is a graph comparing REVENUE and TIME._  
_2. Choose a different variable to plot_

---

### Inform Interactions 
#### Reduce the complexity of using Watson by informing the user's interactions as they collaborate with Watson to accomplish desired tasks. 

---

![p2-06](https://cloud.githubusercontent.com/assets/9341504/7052406/ff7f63ce-ddf3-11e4-9a8d-de51c67c7ad6.png)
Demonstrate Watson’s heavy lifting with visual metaphors and indications of the actions Watson takes.

Example: Indicate what Watson is doing  
_1. “Watson is analyzing 115 out of 150 data sets”_

---

![p2-07](https://cloud.githubusercontent.com/assets/9341504/7052407/ff8044f6-ddf3-11e4-81b3-b99599fd9418.png)
Increase transparency when it helps the user trust the accuracy of the insights Watson returns.

Example: Provide evidence for insights  
_1. “This answer was chosen because...”_

---

![p2-05](https://cloud.githubusercontent.com/assets/9341504/7052403/ff71ee6a-ddf3-11e4-9826-08eba56fab7d.png)
Present insights early on, with an indication of accuracy or obscurity.

Example: Show primary insights first, then load others  
_1. Primary insights_  
_2. “See other hypotheses”_

---

![p2-08](https://cloud.githubusercontent.com/assets/9341504/7052404/ff7e725c-ddf3-11e4-9ad6-4322800a00d9.png)
Display Watson’s insights as the user needs them, so that interfaces aren’t cluttered or overwhelming.

Example: Progressive disclosure  
_1. “Show / Hide additional explanation”_  
_2. Additional explanation_

---

### 3. Offer Control  
#### Let the user choose more help or less help by offering control when it is wanted. Watson experiences should naturally adapt to amplify the user's abilities and expertise.

---  

![p3-09](https://cloud.githubusercontent.com/assets/9341504/7052408/ff80d2d6-ddf3-11e4-845b-be76b569bfb4.png)
Denote a clear best path through the experience, while accommodating alternatives and seamless undos.

Example: Show a clear best path, with alternatives  
_1. Primary action_  
_2. Secondary action_  
_3. Alternative actions_

---

![p3-10](https://cloud.githubusercontent.com/assets/9341504/7052405/ff7ed53a-ddf3-11e4-9545-1c028ccbf3c3.png)
Support users with copy and visual design that indicate collaboration or a conversation.

Example: Use copy and visual design to show collaboration  
_1. “You want to accomplish ___________”_  
_2. “Watson can do these actions to help you get there.” _  
_3. Next steps for the user to choose from_

---

![p3-11](https://cloud.githubusercontent.com/assets/9341504/7052409/ff8da204-ddf3-11e4-9c7b-3d5ded89f3dd.png)
Provide manual personalization options that are performed by the user, such as feedback mechanisms for users to "teach" Watson.

Example: Provide feedback mechanisms  
_1. “Teach Watson which filters are important to you”_

---

![p3-12](https://cloud.githubusercontent.com/assets/9341504/7052410/ff8e18ec-ddf3-11e4-8fb2-31edfe073ea0.png)
Provide automatic personalization options that are performed by Watson, such as gathering user information and preferences to apply to the experience.

Example: Automatic, personalized recommendations  
_1. Recommendations based on saved queries_

---

#### Callouts
Callout: This relies on the principle of Introducing Cognitive.
Callout: This relies on the principle of Informing Interactions.
Callout: This relies on the principle of Offering Control.

---

#### Goals for the Design Principles
They are explicitly related to Watson.  
Designers use them.  
Designers remember them.  

---

#### Principle 1 (as-is)  
**Give the user a set of cognitive training wheels.**  
_Introduce cognitive computing to first-time users and continue to provide unobtrusive support as needed._  

- Clarify Watson’s capabilities with hierarchy, copy, and interactions to help set appropriate user expectations.  
- Educate the user throughout the experience without interrupting his or her workflow. Integrate additional explanation into the visual hierarchy as a secondary focus so that it doesn’t get in the way of more experienced users.
- Reinforce cognitive behaviors with intelligent defaults and positive feedback in order to gradually adjust the user’s habits.


#### Principle 2 (as-is)
**Sophisticated technology, ready for a novice driver.**  
_Make it easy for a user to perform desired tasks and use Watson to discover valuable insights._  

- Present insights as quickly as possible, with an indication of accuracy or obscurity.
- Demonstrate Watson’s heavy lifting with visual metaphors and indications of the actions Watson takes. Increase transparency when it helps the user trust the accuracy of the insights Watson returns.
- Display Watson’s insights as the user needs them, so that interfaces aren’t cluttered or overwhelming. This technique, known as progressive disclosure, improves usability by displaying only the relevant information needed to complete a given task.


#### Principle 3 (as-is)
**Let the user choose to take the highways or byways.**  
_Enable the user to maintain control when it's wanted. Watson experiences should naturally adapt to amplify the user's abilities and expertise._  

- Denote a clear best path through the experience, while accommodating alternatives and seamless undos if the user wants to try something else.
- Support users with visual design and copy that indicate collaboration or a conversation. Demonstrate that users learn from Watson, and at the same time, Watson learns from them.
- Provide personalization options that are both manual (performed by the user) and automatic (performed by Watson). Gather user information and preferences to apply to the experience, as well as enabling a cycle of continuous feedback between Watson and the user.

---
### Headings based on the "[6 Universal Experiences]"
1. Get Started
2. Everyday Use
3. Get Support (option A) | Adaptive Control (option B)

### Mildly Cheesy (But Memorable!) Transportation-Themed Taglines
1. Give the user a set of cognitive training wheels.  
2. Sophisticated technology, ready for a novice driver.  
3. Let the user choose to take the highways or byways.

### Short Headings (verb-oriented)
1. Introduce Cognitive  
2. Inform Interactions  
3. Offer Control (option A) | Personalize Experiences (option B)

### Short Headings (noun-oriented)  
1. Cognitive Onboarding  
2. Easy-to-Use Complexity (option A) | Worth-it-to-Learn Complexity (option B)  
3. "You" Experiences

### Less Memorable (But Descriptive) Taglines  
1. Make it simple for users to start, without getting in their way.  
2. Explain what Watson is doing when it helps the user.  
3. Offer up control when the user wants it.  
[6 Universal Experiences]:http://www.ibm.com/design/language/framework/experience.shtml

---

#### Synthesis from User Testing
**VISUALS**
* work on legibility & consistency (e.g. color, device size, where text is displayed)
* level of abstraction is good
* make sure to clearly call out/emphasize the key part of the visual example
* good job on making visuals feel relatable to multiple products
* good job on showing copy in the context of a UI

**MEMORABILITY**
* mediocre
* it might help to make each principle feel more like a unit
* there's a lot to look at – play with hierarchy

**COPY**
* short headings are the clear winner
* work on hierarchy
* don't use italics on the sub-heading
* some typos and minor wording tweaks

**OTHER IDEAS (for later)**
* show examples of the principles in actual products
* interactivity could help make the principles clearer