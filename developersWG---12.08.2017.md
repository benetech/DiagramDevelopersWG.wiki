Developers WG Meeting 12/08/17
# Attendees:
Charles, Sina, Neil, Glinda, Jesse, Mario, John G.

# Regrets:
Doug, Richard, Amaya

# Agenda
1. Status Reports
1a. Drag and Drop Update
1b. Math in EPUB Update
2. Extended Descriptions Update
3. Accessibility Code Sprint Update for 2018
4. Diagram Report 2018
5. Identify at least 4 features or functions DIAGRAM can build or test that are useful for students with disabilities other than print disabilities
6. What can we add to our accessibility repository to help get us to 15 samples by the end of 2018?  In addition to the work in Accessible Drag and Drop, I was planning on adding Accessible Video players which we can link to? What other things could we consider adding that goes beyond traditional print disabilities?
7. What is new and exciting and should be on DIAGRAM's radar for 2018?
8. Any other business?


# Action Items:

1.	Charles/Neil to reach out again to Readium to fix this issue with Readium’s MathJax implementation.
2.	Sina: to check aria details latest specification to see if this will meet our immediate needs on visibility of the extended descriptions linked to.
3.	Jesse to finish filling out the Drag and Drop Google Sheet with Phet Examples.
4.	Sina will ask around if there is some corpus that has a thesaurus of simple elementary words and their complex counterparts which can be used in word simplification.
5.	Charles to get the accessible Bar chart example from Doug.
6.	Sina to get Charles his Bookmarklet that strips out all images from a page and replaces them inline with its alttext.
ACTION: Neil to finish the code cleanup and give Charles the “Lean Math Editor” code to add to our Code repo.
Charles: ACTION: Charles get Sina a demo of the a11y output from one of those simulations.

# Minutes:

## MathML Update
Charles: So on the mathML front, right now we are blocked on Readium’s lack of support with mathML and how its use of MathJax create an SVG of the mathML and for some reason doesn’t make the MathML Visible to a Screen Reader.  We will need to work with Daniel and possibly Peter to figure out why this is happening and see if this can be addressed.  I believe that is where this stands not sure if this is something Neil you can drive forward or not.  I plan to start attending Readium Dev meetings but they have been in conflict with other meetings of mine thus far.  I asked Ric Write to join and see if we can get this issue onto a future agenda which he is agreeable to.  It would be good if we all attend that meeting once it is scheduled to discuss the issue and see what the solution is and how wide spread is this

Neil:
 they didn’t configure MathJax correctly in Readium.
Should be a simple change for them and we should join the calls.

ACTION: Charles/Neil to reach out again to Readium to fix this issue.

Sina: Who do we know at Pearson?
I was talking to Derek Reimer, got a textbook he said the math was accessible NVDA read him the equations and images has alt.  I would love to know or how did they do it?

Neil: 4 years ago part of group design standards (NIMAS) for print book and Pearson was the most active partner, they said they want to include MathML in their products… maybe they finally did it.  They had MathML in their workflow.  

Sina: Charles to copy of book. Snipit of book from Derek R.

## Drag and Drop Update

Sina: Jason, Jesse, Jason, categorizing, using touch or keyboard with different drag and drop behavior there is a google sheet which enumerates these examples 
Easy/medium / hard and URLs to solutions in the wild, IOS11 has some new advance D&D features. 
Counting, sorting, eyes free user and possible drop locations, and we will share both of these documents with this group and others in DIAGRAM.

Charles: I have finished moving some of the content over and assigned Jesse the task of filling in a few rows before we send it onto Jason for final tweaks before we publish our documents to a wider audience for feedback.

Jesse: just adding some content now.
ACTION: Jesse to finish filling out the Drag and Drop Google Sheet with Phet Examples.

## Long Descriptions

Charles:  There is the TODO item on your plate Sina for making an elegant Java Script based solution for inline extended descriptions being made visible and dropping into place on demand by the user.  This wasn’t what I was thinking of for this item, although we can talk about it as a possible solution.
What I wanted to bring up is currently in the DIAGRAM Center’s website, best practices, sample image book we have references to outdate and incorrect data (ie. aria-describedAt references, aria-describedBy pointing to a hidden aside, longdesc, etc.)

A month ago, Benetech did some work for SAGE Publishing and gave them a few thousand extended image descriptions for over 60 textbooks which they needed to describe due to the University of Phoenix new requirements that all EPUB books they procure must be accessible and pass WCAG AA.  We did this work which was enlightening to say the least, but when SAGE tried to use current recommended techniques to add the extended descriptions using aria-describedby to a hidden aside in the reading systems they tested the descriptions was dropped, and even if they weren’t they wouldn’t have liked the results since our extended image descriptions in over 50% of the cases were very complex, with multiple paragraphs, tables and lists intermixed and aria-describedby flattens the text making it non-navigable and increasing cognitive load etc.  So, we teamed up with the RNIB, DAISY and came up with a brute force way which I agree isn’t elegant but works which is to have after the image a clickable image (small icon) with alt text “Description” which is a link to a noteref at either the end of the chapter or at the back of the book and then having a link back to where the user was from the descriptions (note these are 1:1 links, there aren’t any duplicate images pointing to the same description).  We have tested this and for the most part this works great but more testing is happening I was just going to bring this up to the team and let them know we are working on updating website accordingly and what the future could also be with W3C ARIA-details / HTML Details once that is a recommendation, along with the approach Sina is putting forward.


Sina: Aria Details is visible on the screen. Optionally visible as the spec is currently being thought about.  I would argue there is no good solution. 

Charles: I am pretty sure that the current spec has this issue of visibility as a “Should” not a “Must” and therefore we could still have this as a solution although ultimately, we will need techniques to make these visible to other disabilities other than Screen reader users.

Sina: ACTION to check aria details.


## Accessibility Code Sprint Update for 2018

Charles: We will not have a CSUN Code sprint this year, but instead sometime during the first half of 2018 we will be working on having an accessibility Code sprint here in the Bay area.  We are looking for corporate sponsorship and hope to get some bay area talent to join our hack-a-ton.

Neil: would not be tied some other event?

Charles: We could if there is one which makes sense but nothing yet has jumped out as a possibility.

## Diagram Report 2018

Charles: We are looking for feedback on the 2017 DIAGRAM report to add to our newsletter so please send in your comments if you have any.  We will be sending out a Survey shortly with the areas we are considering for the 2018 report and if you have any suggestions please feel free to suggest any you think we should include.

Mario: Accessible Data Visualization?

Charles: Yes this is already one of the choices thanks, looking at the entire list may help you see if anything has been overlooked.  


## Areas DIAGRAM should look into:

Charles: Identify at least 4 features or functions DIAGRAM can build or test that are useful for students with disabilities other than print disabilities

Neil: cognitive simplification?

Sina: Readability and other features like that and go beyond that.  On iPhone if you left address readability will strip-out all ads etc.
Hope is website is coded responsive and zooming, and what the best practice is for native technologies to encourage others to bake it in.

Sina: Is there a corpus translation of complex to simplified?

Sina: that would be fun to get our hands on.

Neil: maybe DIAGRAM start building thesaurus and look up based on word length. Then someone could go through and prune.

WordNet and distances for meaning, find syllable count/ lookup grade lists grade 1-7 word lists.    If we had that data, we could either heuristically 
Maybe there is a corpus we could just use.

ACTION: Sina will ask around if there is some corpus that has a thesaurus of simple elementary words and their complex counterparts which can be used in word simplification.

Sina: If we could add a bookmarklet to replace the text with the simplified version and getting the simplified version semnet / wordnet, prototype would be easy.
Words have multiple meaning and nuance would be tricky but probably doable.

Charles: Right and then if you can hover overtop of or get some indication that this word was changed and what the original word was this would be a very useful tool.

Sina: Autism spec. I created a script that went through and in a separate pane showed a list of images of common words found in the paragraph. Prototype does takes a paragraph and presents in another frame all the images that what you are reading about.  Certain disabilities could use.  Runs Noun phrase lookup.

Sina: what ever happened speech input on math? 

Neil: I am pushing Sue-Ann on this front.  I would like to do that and opens this up to other disability groups.
Sina: this needs funding for this.

Neil: If I work on this I wont to make some forward progress on this.  

Sina: this is a NSF grant waiting to happen.

Neil: Maybe an IES grant.


## DIAGRAM’s Accessibility Repository

What can we add to our accessibility repository to help get us to 15 samples by the end of 2018?  In addition to the work in Accessible Drag and Drop, I was planning on adding Accessible Video players which we can link to? What other things could we consider adding that goes beyond traditional print disabilities?  OzPlayer was one, and there was another I was considering since OzPlayer is proprietary.

Sina: AblePlayer is one but that is a complete solution, not sure if we can get credit for that or not.

Charles: we absolutely do, this isn’t just of items we create but will be a one stop shop for people to go to find out all accessible solutions so if we point to our own working code, or someone else’s plugin this is what we want.  We will eventually create a front end so a user can say I need an accessible X, and we give them all solutions that we know of.

Sina: exposing of long descriptions to sighted and non-sighted.

Sina: Get the accessible Bar chart example from Doug.
ACTION: Charles to get the accessible Bar chart example from Doug.

Sina: we need an Accessible auto-complete when you are typing when do you do the aria-live do you say 4 options.  Should not be very complex but 99% of developers do not make these fields accessible.

Sina: I have a Bookmarklet to donate to DIAGRAM’s Repo, on a dare to JS strips the images out of a page, and replaces with the alt-text, if you write good altext shows eyes free user.  I do think that the WAVE A11Y toolbar might also have this in.

ACTION: Sina to get Charles his Bookmarklet that strips out all images from a page and replaces them inline with its alttext.

Neil: John Gardner has the “Lean Math Editor” he sent me code to clean up and put into the repository.  That would be something I will do and add soonish.

ACTION: Neil to finish the code cleanup and give Charles the “Lean Math Editor” code to add to our Code repo.

## What is new and exciting and should be on DIAGRAM's radar for 2018?

Sina: Using machine Learning for audio descriptions for video.
I believe in the next 2 years, increase in Augmented Reality everyone from earbuds to phones to come up with low/high-tech solutions for and unlike UI / Games and even the default a11y is not there.  
AR is not even a 5% chance. Rendering engines not using primitives, low visions to zoom in on the AR, color blindness sensitive to flashes so many things to play with in this space.  AR kit in apple etc.

## Any other business?

Charles: We saw a great Demo from Sonar on their game approach to creating simulations.  Now the Tool itself isn’t accessible but they say the output can be made accessible.  I would love to get your feedback on this as they are trying to sell the IP but Benetech might not have the funds to do this and we obviously would have to make it open source.  I shared this with Jesse.

Jesse: was very powerful, buttons, fonts, is all drawn on canvas there are no HTML buttons, no fonts all drawn.  This was very similar to the approach PHET did and the goal is to make that stuff accessible.  

Sina: I would love to see the output.

Charles: ACTION: Charles get Sina a demo of the a11y output from one of those simulations.

Jesse: this was from PHET webGL/Canvas/SVG etc. and then we add ARIA and HTML techniques to support accessibility. 

Charles: Thanks, everyone for an amazing 2017 and have a very Merry Christmas and New Years and looking forward to working with you all in 2018.