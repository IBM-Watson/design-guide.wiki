Conducted on 3/9/15  
Products Currently Working On -  
Chef Watson, Developer Cloud, Machine Translation, QA Tool, Watson Knowledge Studio, Watson Explore

## FONTS
### Which fonts do you use?
**D1** - Helvetica Neue for IBM - One front end she works with has this font stack, but the other one doesn't.  
**D2** - Everything she does is for the web, font stack, Helvetica Neue for IBM, Helvetica, Arial, they have to be in line with marketing and that’s what they use.  Found the font stack through inspecting the marketing site.  Everything is in flux, they decided to not use Open Sans because it felt out of character with the other other fonts.  
**D3** - Helvetica Neue for IBM, if something that is not getting shown to anybody Arial Tahoma  
**D4** - 
**D5** - 

###How do you decide which font to use?
**D1** - She started working in an internship, that's what she used then and she's carried it through.  
**D2** - Currently going through a redesign, the biggest concern is accessibility  
**D3** - If it’s anything official, the default H for IBM, then all the variation  
**D4** - 
**D5** - 

###What are your fall back fonts when you can't use your first choice?
**D1** - Doesn't use anything outside of Helvetica. She leaves the fallback fonts to the front end devs.  
**D2** - Arial  
**D3** - Whatever is in the library, font-family: "Helvetica Neue for IBM", Helvetica, "Open Sans", Arial, sans-serif;  
**D4** - 
**D5** - 

###How do you make decisions on letter-spacing, line-height, size ratios?
**D1** - She uses the IBM DL for type scale, if it looks right, then she keeps it.  Same with line spacing.  Letter spacing - 5, she has to go to her front end to check it.    
**D2** - Starts out with a rough type scale and adjusts from there, eyeing it.  They try to be in scalable units (mobile first)  
**D3** - Currently, she’s doing wireframes that uses the default bootstrap styling.  If there was a library she could refer to, she would go to that.  
**D4** - 
**D5** - 

## COLOR
###How do you determine which colors to use? (look, feel, personality, rules, tool)
**D1** - Trial and error, she was using the very first color palette until the new IBM Design one came out.  She really likes the blue that was used.  
**D2** - The blue and green, uses whatever looks with those two and pick ones that are accessible, usually grays and whites  
**D3** - She tries to use the Watson colors when she can, since the blue and green aren’t accessible, she’ll use them for text and not background colors.  She defaulted to the IBM Design color palette, she makes sure to check the color contrast.  Body text is neutral grey 50.  
**D4** - 
**D5** - 

###How do you determine your color ratio (color heirarchy)?
**D1** - White and grey, blue and green as accents.  She tried to come up with a system, but with her product.  
**D2** - Ad hock, wants to define with her next redesign.  Before there was no content, therefore the hierarchy was a little pieced together.  
**D3** - Her design was very minimal, blue was primary action (link, button), used blue as header, all body text grey 50 then they needed an alert bg color, she used a tint of one of the greens.  Color was used very minimally.  
**D4** - 
**D5** - 


## GRID
###If you use a grid, how do you determine what grid structure to use?
**D1** - She loves grid, pro grid,looked at the 960 grid, as things progressed and she had to keep changing things around she had to drop it.  
**D2** - Yes!  12 column grid, she chose it because it was divisible by a lot of numbers  
**D3** - Uses the Bootstrap grid, UI was basic no need to go beyond a basic grid structure.  
**D4** - 
**D5** - 


##MOBILE
###How do you design for mobile?  Mobile first?
**D1** - She's not currently.  
**D2** - They are now, but did not at first.  James was the only front end at the time and didn’t have experience developing for production level.  He was trying to get the best possible thing out.  Demos have been designed mobile first, and they’re going to continue that process.  
**D3** - Trying to do mobile first, within reason since the application won’t be used in mobile it will only go down to tablet size.  
**D4** - 
**D5** - 

###Anything specific for mobile?  Fallback fonts, graphics, etc?
**D1** - Nope.  
**D2** - Likes grids!  If adhering to grid, there will be natural break points.  Graphics can be broken on new line or scaled for mobile. Uses Rem for font units.  
**D3** - More thought into designing navigation, i.e. the hamburger menu.  Making sure the content makes sense and is in the right order vs. stacking and not wanting to hide things.  Thinking touch vs. click.
**D4** - 
**D5** - 

##PRODUCT
###How do you show it is a Watson product? (rely on color, use avatar, watermark?)
**D1** - Upper left hand corner has the logo, she's recently fallen in love with a certain header.  
**D2** - Through the color scheme, trying to follow the IBM DL through graphic elements. Maybe the copy?  Something that is changing based on talking with marketing.  
**D3** - Title: IBM Watson Tool with Machine Translation directly below it.  There’s a Machine Translation Logo.  Uses the avatar as a loading graphic.  
**D4** - 
**D5** - 

###Logo - how do you treat the Watson logo?  Any guidelines you refer to?
**D1** - No, she just knows that it needs to go somewhere.  
**D2** - It varies, especially with the dev cloud they can brand the experience, but you’re not asking Watson questions.  When demo applications are built, you don’t want IBM or Watson stamped all over it.  
Logo Type - She had to recreate it in SVG, rarely uses it.  If it is used, top left corner  
Avatar - Used as interaction  
**D3** - Doesn’t use the Watson logo currently.  
**D4** - 
**D5** - 

###Other products you have seen that treat their brand awesome?
**D1** - She's going to get back to me.  
**D2** - Google’s Material Design - just something that is very clear, something that anyone can use if they want to design something well.  
Apple - invisible branding, immediate association  
**D3** - Coke, Nike, McDonalds - so big enough that you don’t need text next to their logo.  You can do whatever you want with that logo and still recognize it.  
**D4** - 
**D5** - 

##OTHER
###How do you handle/determine white space?
**D1** - She LOVES white space.  She has no problem with excess white space... makes her happy.  She uses her content, lines it up where to go.  
**D2** - Difficult to determine when doing responsive design. Uses it as a guide for determining sections of content. What looks good, feels right in the layout.  It can be a powerful or quiet statement.  
**D3** - Been trying to align their styling with other Watson UI’s - WDA, uses the Design Language as well, since those use white space it’s easy to reflect that in her designs.  It’s more just calculating it by eye.  
**D4** - 
**D5** - 

###How do you do determine margins/padding around elements?
**D1** - No guidelines, just what looks good.  She'll wing it first, then adjust to maybe increments of 5-10.  
**D2** - Depends on layouts vs. Something really specific and controlled (i.e. logo, buttons - had to be very defined), in layout elements it is usually what feels good.  She determines it in code vs. Illustrator, proportions look different.  
**D3** - No specific guideline, based on eye.  Trying to not use fixed, but more percentages.  
**D4** - 
**D5** - 

###Tools of your trade?  What do you usually work in?
**D1** - Illustrator, Sketch - useful for vector/pdf, Trying to get into code a little more.  
**D2** - Almost entirely in Illustrator.  She used to red line, export to PDF for her FED.  Now that they have a working relationship, they can speak to different elements on a grid (i.e. this thing needs to be 2 columns vs 3).  He takes a first pass at the CSS, then they work together for a couple hours to refine.  
**D3** - Code — if any vector work, she uses Illustrator but not too often.  Firebug in browser.  She did UX in post-its and sketching then went to the browser.  Ricardo would make changes in the mid-fi, so she could make changes easier and more often.  Sometimes though, they went to code soon and would have to start over.  
**D4** - 
**D5** - 

###Any other ways you've used the IBM Design Language?
**D1** - She goes to the Design Language for inspiration, she likes seeing what other Watson products are doing.  She gets access to other Watson products through the all hands meeting.  
**D2** - Use it for things like graphical standards, she doesn’t design interfaces so it’s not a 1:1 direct relationship (i.e. the icons are made to be used for software).  They haven’t moved to the new palette yet.  Use for text scales, flat clean style.  
**D3** - Referenced the motion stuff, doesn’t reference the color palette anymore (hard to get to and to grab the hex values).  She has gone as far as creating her own HTML document with all the hex values in their that are easy to grab.  She likes to use the gallery as inspiration.  
**D4** - 
**D5** - 

###When you've made all your visual design choices, what will cause you to make changes?
**D1** - Meetings, user research, she has a Facebook group (Chef Watson)  
**D2** - Research and usability testing, accessibility  
**D3** - Research, user interviews, project was progressing so quickly that she couldn’t spend getting the refinement down.  
**D4** - 
**D5** - 

###Any other style guides outside of IBM Design you like to reference?  What do you like about them?
**D1** - Dribbble, Behance, Pinterest, things that link out to other pages, Google Style Guides.  
**D2** - She created a mood board before before starting on this project.  
**D3** - Too many to write here :)  
**D4** - 
**D5** - 