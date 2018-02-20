# Developers WG Meeting 1/29/18
## Present:  
Charles, Amaya, Sue-Ann, Jason, Neil, Tara, Jesse, Richard, Bruce, Sina, Doug, Glinda

## Regrets: 
Mario

## Action Items from this meeting

* Charles: to schedule a meeting that Doug suggested "prototype things rapidly in a browser extension: talking about the possibility of browser extension as At readers" 
* Sina: to get Charles his Bookmarklet that strips out all images from a page and replaces them in-line with its alt-text
* Charles:  I will send out an email to John Gardner and copy Sina/Neil to find out who is working on the code cleanup of “Lean Math Editor”
* Charles: Schedule follow-up meeting with Sina on SONAR accessible simulations development system.
* Charles: Check the Drag & Drop spreadsheet miss-classification "wescheme editor application is listed as simple"
* Jason: Drag and Drop examples from Fluid Project to be brought into our spreadsheet
* Charles: Schedule a followup meeting with Sina & Neil on WebReaders handling of reading MathML in EPUBs from Bookshare
* Doug: Send out some details/specifications of what his new 3D Laser cutter can do.

## Action Items from Last meeting

* Charles/Neil to reach out again to Readium to fix this issue with Readium’s MathJax implementation. 
DONE, will give an update during the mathML agenda item.

* Sina: to check aria details latest specification to see if this will meet our immediate needs on visibility of the extended descriptions linked to.
Sina - The conversation that didn’t happen was also the follow up with you and me around using EPUB for mCA, so I almost want to hold off on giving a yay or nay. It started out pointing to an element that’s visually surfaced. I want to make sure the long description is addressed to our satisfaction.

* Jesse to finish filling out the Drag and Drop Google Sheet with Phet Examples.
We are good on this

* Sina will ask around if there is some corpus that has a thesaurus of simple elementary words and their complex counterparts which can be used in word simplification.

Sina: There are some. I’m still having those discussions. I have a call schedule don the NLp side of things. There are a couple of national standards, for example, people  like Library of Congress use them, for accepted simplified English. What I am unclear on is the linkage between that corpus and the overall English language. I know the lists exist independently, but I don’t know if the linkage is known or if we need to do a word net, or sim net distance. If that’s the case it’s an API call so not the end of the world. I feel better about the strategy, though I’m still not 100%. 

Jason -I’ve been reading about the successes in neural networks performing semantic tasks including  language simplification,s o areas of text simplification seem well developed and we can expect them to be developed further. But beyond that I think that the challenge for applying this to user interfaces or to educational materials, can a network simplify in a ay that doesn’t produce nonsense, and are there semantic hints we should provide to facilitate text simplification algorithms? Does assistive simplification where you provide appropriate hints in markup metadata give you better results.

Sina - I agree and keep in mind unintentional lossiness and also unintentional conflation of terms that in the simplification lose something critical. Certain things are more critical to explain as opposed to exposition which can be simplified with less risk.

Jason - right that’s part of what I was concerned about. One of them has to do with infrances a person can make from the content. Different terms have different associations and allow people to draw different kinds of inferences. To what extend a simplification is misleading and the extent that it is helpful will depend on a variety of factors. I would need to see work on the idea of assistive simplification as a general approach. People have also talked about the use of iconic symbols to assist comprehension. 

Neil - I agree with all that, but am dubious about getting more than a handful of authors to add that type of semantic information to their document.

Sina - we only have so many folks willing to do semantic stuff, so I do have that concern also about authors. A good conversation to possibly have would be if we want to hop on a call, Charles, Jason and myself and anyone else, using generating networks to synthesize a simplifier. I need to go back and forth with Jason on what the evaluation metric and standards criteria would be there.

Jason - i think that sound good. I will put forward ideas and I would like to add the problem of author introduction is a challenge and I wonder to what extent it’ possible to have software that operates as a spell check type thing that identifies places where this would be needed and provide appropriate prompting. 

Sina - Semantic disambiguation linter

Neil- I have seen things that say “this is too complicated”

Clayton - - people might have seen work by Ginny Reddish. They simplified a model lease f and one of the things they did was replace the term security deposit with language that they thought people would understand, and they were totally wrong. People interested in model leases know what that means, so it made it harder to understand. So illustrates Jason’s point about the importance of context. 

Sina - I also think that Clayton, my gut tells me this problem is not solvable without the personalization piece and the one output simplifier won’t get far. And we need to allow some level of knob to adjust. 

Clayton - I think you’re right and it’s a deep project, but one we should be thinking about. 

* Charles to get the accessible Bar chart example from Doug.
Doug didn’t feel it was ready yet but will work with Charles to see about how he can participate in the repo.

Doug - for other people I want to note that it is pretty prototyping. If we are doing a code library it should be components people can take and operate out of the box. But I think there are other opportunities for code libraries or components like web components or browser extensions, that we could work on. 
It shouldn’t be hard to create a browser extension, will be really useful.So if anyone else is interested in talking about the possibility of browser extension as At readers, I’m interested in that conversation.

Sina - I’d be interested in hoping on. We could have two extensions a sandbox and something more user facing that we could contribute to in like a production model where things could mature. 

Charles - that’s how I envisioned this. There are two code repos, one that has “-dev” at the end and that’s where the sandbox was I was thinking and then we move things over to the main repo. Doug, I know we have to do some more clean up from the CSUN drag and drop examples. And we can see what else we should add to the formal repo.

Doug - if you are interested in taking any of my code samples, if you want me to clean them up and make simpler versions that are easier to pull in to a code base, I’m willing to do that. I’m just saying we should make sure that the stuff is ready.

Sina - let’s have that design conversation. That could be really easy to do. 

Doug - If we can prototype things rapidly in a browser extension, then we can approach AT vendors and say this is functionality we think you should add. 

* Sina to get Charles his Bookmarklet that strips out all images from a page and replaces them in-line with its alt-text.
Not Started, yell at Sina by end of day today

* Neil to finish the code cleanup and give Charles the “Lean Math Editor” code to add to our Code repo.

Neil - I have not done anything on that. I did see some discussion that someone else was working on it. John Gardner mentioned it. So I think someone else may be doing that. 

Sina - I saw that discussion as well. The one on the blind math list. It’s not a competition, it may be get the repo up and running and pretty up things later on. Let’s just take from it what we can.

Charles - I will send out an email to John and copy you two and find out who that other person is and see where we want to go with that. 

* Charles get Sina a demo of the a11y output from one of those SONAR simulations.
Done, Further follow with Sina needed.

## Agenda
### 1) Last Minutes Dec 08, 2017

### 2) DIAGRAM 2018 Focus
Charles: Diagram Center will be focusing this year on Students with disabilities not traditionally associated with print disabilities. For example Dyslexia, Hard of Hearing, Cognitive, physical disabilities, etc. I know personally that many of the technical working groups which I am involved with have a lot of expertise with Visual Impairments and it will be a challenge to get technical expertise we need for other disabilities.
It is my hope that between Technical Advisory SubCommittee  and the General Advisory Committee that we can get some help in recruiting those with the skills we need to help us identify the issues facing these students with disabilities we are not as familiar with and to guide us in what we can do to help these students thrive in school.
One area which I think will help all students no matter their disability is Personalization. Within the W3C standards body, there is work being done to add semantic markup to items on the Web to help in this effort. As of November 2017, I am the co-facilitator of the ARIA Personalization Task Force along with Lisa Seeman formerly from IBM. We are currently working on a specification to add semantic markup to the web. We are defining a vocabulary of terms which can be added and a User Agent would be able to help customize the look and feel of a webpage. Such as hiding things which may be distracting, or modifying common elements of a page as to have the same user experience no matter which website the user is on, so the Home button would always look the same and may and possibly even position items in the same location for all pages (ie. have the home button in the top left hand corner which looks like a house).
 
In addition WCAG 2.1 is currently getting close to being finalized which also has some new Success Criteria we are excited to have added. Contextual information for controls, symbols, and regions can be programmatically determined using a publicly available vocabulary.
Success Criterion 1.3.4 Identify Common Purpose (AA)
Success Criterion 1.3.5 Contextual Information (AAA)

To help us with this effort into cognitive disabilities we have Clayton Lewis joining the DIAGRAM center as a strategic advisor.
 
Clayton -  I will be here for six months. We will be doing a code sprint focused on non-print disabilities, and I’d love to hear of any work you know of that people are doing that fits under this heading. 

Richard - Clayton, can you say a bit more? Where are you doing this work?

Clayton - I’m based in Palo Alto, and I will be working roughly half time for DIAGRAM and half time for the Colman Institute, developing a white paper on advances in machine learning for people with cognitive disabilities. I will be trying to interview many people in the many groups in this area that are doing research on machine learning. Richard, I think you are familiar with the logic of this, Richard and Shawn Kane and I did a competing research session on computer science and disabilities and what we are doing with machine learning is a special case of that. So we want to make people on the machine learning side be aware of the potential applications for the work.

Richard - and some of this is already happening at places like Microsoft and Google with people interested in accessibility applications.

Jason - an aside on that, I’m in the midst of reading a monograph where the authors argue that relatively simple neural network based systems are able to reproduce the developmental properties that we find in the hard acquisition of the conceptual understanding in children and that they are able to exhibit some of the semantic properties that we find in knowledge and inference. If that can extend further, we might find we can make more sophisticated adaptations. It’s an interesting book, I can share a reference to it. 

### 3) TASC Meeting Minutes Jan 17, 2017
Matt: to send Charles information on SpringRoll, and the project work for color blindness.

Charles: to schedule a meeting invite with Lisa, Sina and others to further discuss the issues Lisa and her student is having with Math in higher ed.

Clayton: to follow up with Emily regarding PHET IO and Code sprint
Given the grade level they are working at, they would like to see something done to make more of the simulations workable, particularly at the third grade level. So I’m hoping that will give us a concrete target for understanding some of what is at stake. 

Bruce - In our work with PhET on our project to sonify the PhET simulations, some of what we are doing is involving students in the autistic spectrum and they are finding a lot of uses, so there is a tide moving in that direction, so I applaud the idea to expand the interests lower in the age, and reading level. 

Clayton: to see about recruiting some teachers for a Code Sprint or other convening, “Wish I was” social media type event possibly.

### 4) Drag and Drop Analysis of documents reviewed
Comments:

Charles: this is work that Jason spear headed in our drag and drop sub-comittee. If people  have comments on what they have reviewed to date I’d love to hear them, or you can send them to me in an email. 

Jason - If you want background I can also provide background.

Clayton - If I followed, in the spreadsheet, wescheme editor application is listed as simple. Can you elaborate that, I thought it shared attributes with a more complex one.

Sina - I am surprised it was under simple. It might be a typo. There are multiple examples of drag and drop in we scheme, some may be simple but the rest need to be in intermediate or advanced.

Jason - the simple designation refers to how easy will it be to make accessible

Sina - we need to do a consistency check there. 

Clayton -  Fluid Project examples. One type of example was photo sorting. But they were interested in things like portal sites as well, so you have modules of content that need to be rearranged. That’s commonly done by a drag and drop kind of thing. So examples of that kind might be included. 

Jason - on the fluid project, I’m familiar with some of the examples, but I don’t think they were brought in and incorporated in the formal analysis of examples and they probably should be. 

Charles: If everyone can send me a quick email with feedback or just to say that what we came up with is good. 

### 5) Math In EPUB MathJax issue encountered
Thanks to Neil we have a more robust method to encapsulate the mathML so that we can make it available to AT when we feel the reading environment will be able to interact with the mathML directly and when this is not the case either an image, HTML, or CSS fallback will be provided with associated alt text description of the math.
Here are the links to the 3 demo pages as read by Readium’s cloud reader as well as the GitHub repository where you can find the EPUBs of these.
Image Fallback in Readium
HTML Fallback in Readium
CSS Fallback in Readium

In Bookshares WebReader 
Since it is an older version of Readium I expect there will be problems since there won’t be any Javascript present.

Sina - so do we need to revisit the compatibility matrix?

Charles - we might

Neil - I think the changes we made were inline with what we set up. But it’s probably time to revisit it.

Charles- We may want to look into how webreader form bookshare handles this since we are looking into how bookshare handles math and what our reccomendations are right now. If we can have somethign that works in web reader even as a fall back si where I’m going with this potentially. So I will test it and we will go from there. I will schedule another EPUB subcommittee meeting. The other thing I’m planning on doing is getting our reading systems committee and start testing the books that I created based on the work we’ve done. I know neil you saw it for the first time and thought there could be issues with Firefox. 

Neil - I think the problem is with Chrome. 

Charles- so we will take this offline and continue on. 

### 6) DIAGRAM Report 2018 

This year’s survey we had 29 responses, and have decided that this year’s Report will include the following:

Removal / Replace:Machine Learning will be replaced by (AI)
We will archive MultiMedia because we are going to focus on other areas. We want to keep it current and we don’t want it to grow exponentially so we will link to the past reports and keep the current report content current. 

Minor Updating: Coding and Multimodal with new Case Studies especially around people with non-print disabilities like autism. 
Major Updates: Personalized Learning, Speech Recognition
Additions: Virtual Reality / Augmented Reality, and Artificial Intelligence.  
Noteworthy: Data Visualizations ranked high and is something we will seriously consider for future reports, but from the survey this didn’t rank as high as VR/AR and AI.

Sina - I think we need to give 360 degree video a treatment. We are seeing a lot more clients asking about the accessibility of it. So maybe under video or virtual reality because some of the mechanisms are the same.

Jason - a suggestion in regards to the analysis of the needs associated with different disabilities, I think it would be useful to develop a conceptual framework to discuss it. If there are issues of working memory, or retention, these can operate across different disabilities, but they are common issues and it would be useful to be clear about what the interplay between common and distinct issues look like in developing the discussion. 

A second suggestion for the DIAGRAM report because I’ve relied on it to some extent for writing a grant proposal, but I didn’t see as an extensive treatment of peer reviewed literature and if you could jump more into that, that would be useful. 

Charles - thank you Jason, that’s great feedback and I would love to potentially quote you on your use of it. 

### 7) Code Sprint Update
We are currently looking at a Bay Area accessible code sprint focused around cognitive disabilities.  We have a few dates in mind at the end of May and into June 
Friday May 18th - Saturday May 19th
Friday June  8th - Saturday June 9th
Friday June 22nd - Saturday June 23rd

Charles - In the survey we will be asking the following questions:
Is there technology you wish we had to support learners with cognitive disability or Autistic learners?

Is there existing technology you especially recommend for these learners? Please describe.

Can you suggest other people we should contact about this? (please provide name and email)
Other suggestions.


### 8) Code Repository Update

At the end of 2017, we have about a half dozen or so examples, some of which came from our 2017 code sprint, where others are some best practices with image descriptions, an accessible video player (ablePlayer), and some ARIA samples of an accessible slider.  My goal this year is to have 18 examples with a stretch goal of 22.  As you can see we don’t have to create the working code ourselves but if we do have some I am all for adding it and giving you all credit for it.  We also can just point to existing examples like we did for the accessible Video player.  From our TASC meeting there were a few samples that I will be adding from various members.  We can also point to existing plugins / bookmarklets etc for browsers, Wordpress, etc.  Anything really that can help make materials accessible is fair game.

8.1) Online Wizard for Accessibility Standards
DAISY has created an Accessible Publishing Knowledge Base which we could link to from something we create.

### 9) Outreach (New WG 26 members)
New starting this year we'll be adding this section to the end of each Working Groups agenda to summarize what we are doing to help meet our DIAGRAM goals, and help promote interworking group communications.

9a) What progress has been made on the group's deliverables?

We will use this information so that all the working group participants know what each other are doing and it will help with our reporting as well.

Sina - we discussed cognitive disabilities and language. 

9b) What target audiences are supported by the work the group is doing? 

Jason - this will depend on research in the area. My impression of cognitive, much more needs to be determined in terms of what works and what solutions need to be, so I think research is an important component of this. In addition to this, other groups that are developing standards need to attend to some of this work as well. So I think it address a plurality of audiences, each for different reasons. 

Charles - We will try and have another meeting before CSUN. 

Doug - I have one last note, as we were on this call I got my glow forge 3D laser printer. It etches and cuts. They are relatively low cost, so if anyone is interested in talking with me about the use of it for embossing for accessibility purposes let me know. 

Jason - can you send out a link to the specifications of what this device does?