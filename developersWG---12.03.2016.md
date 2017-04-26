# Developers Working Group Meeting 12/03/2016

# Attendees
Neil, Alan, Amaya, Charles, Jason, John, Tara, Glinda, Richard, Sina, Anh

# Regrets
Mark, Bruce, Volker

# Discussion
Charles: the approval of the last meeting minutes which was on August 16, I sent the link to the GitHub wiki to the minutes. Does anyone have any comments? We’ve already done the roll call. The action items from the previous meeting. The first one was to create the drag and drop sub group which was done. We’ve created the GitHub repository and had a couple of meetings. Yesterday we had our last meeting and we made some progress. We’ve identified some initial categories of drag and drop and we are going to do a deep dive into some of the easier ones initially. The other action item was for myself and the MathMl EPUB tachniques to reach out to IDPF. There’s been a lot of discussion dn email as we still need help in that area. We need some actual example code that we can try in EPUB. Benetech is working on that. We have a devlopoer that has a few cycles to try and create an EPUB document with techniques. Then we’ll get DAISY to try them out on Reading Systems and check where it stands. Can we make something like having an image of math equations with a long dicription or alt description explaining the math. Then having some timyp of off screen potential model where the mathml can be accessed by assisteive technologies.

Neil: How come you’re n ot trying techniques like MathML and then an SVG fall 
back?

Sina: publishers are the short answer to that question. MathML can’t be the primary thing, so fall back involving an image doesn’t work for them because it means they can’t detech if it exists and fall back to an image. So the primary thing they have to do is an image because that is what makes it look the way they want it to look. I would prefer that MathML is the primary, then tehre’s a fall back like SVG along with a description for that AT that doesn’t support MathMl. Unfortunelty that strategy is basicly not a go with them. So I proposed that the image would be a primary and the mathml would be an attribute and the AT could pull it out or have a third party JS doing it for them so at least the MathMl can be preserved, and the publishers were 100 percent okay with that. Except that the objection was raised and it’s not wrong, though I think we could get around it, but data attributes sould not be for third party scripts, so if we are seeing that we are going to come up with something –html or something-latex, this technically violates the JS data API semantics. So that’s where the discussion ended. I’m happy to continue it, because to me I haven’t heard ag ood solution to the problem, so I’m confused by what you said Charles, about testing these strategies out. I don’t feel there is anything to test. There are plenty of things that would work, but wouldn’t ‘t be accepted by publishers. I would suggest that we take a hard look at that and make sure we understand they’re requirements because they are more than just technical, before we prototype anything. 

Jason: On that point, in relation to the expected W3C work on portable web publications they are looking at taking up, in the next standard, the idea was to discard backwards compatibility with EPUB, so I’m wondering if that means the constraings go away on the publishers side when a backward incompatible epub comes along that was already planned for. If that’s the case how do you look at the forward compatibility?

Sina: so this is the crux of the issue, it’s what I asked. As it stands my understanding is that none of that work solves the problem from the publishers perspective. The legacy devices they support aren’t aware of these later standards. 

Neil: the legacy versions, are they looking at 2.0 or 3.0 readers?
Sina: zero java script

Neil: so they aren’t really looking at 3.0.

Charles: a lot of readers will bar epub that has Java Script in it

Jason: is the standard that is about to be developed that isn’t backward compatible, ist hat the one where they would stop supporting the over devices? 

Sina: the issue there I think is that it still puts them in a bind in respect to having multiple skws being managed. It would really hamper, from their perspective, the adoption of that new standard. It’s explicityly not backward compatible, now we can have a great discussion on if it is going to be SVG, or MathML, but it doesn’t solve the exisiting problem  that on these legacy readers with no java support, this kind of dynamic fall back isn’t possible, so there needs a hackish mechanism in place and an image is already hackish form that perspective, but when we talk about accessibility we have something to extract the semantics. 

Jason: I see a general patent here that is not just specific to this problem, but keeps occurring in different scenarios, standards developmenetn and deployment, software development, people make decisions along the way in a context where they don’t have proper support for accessibility. By the time it comes to working on accessibility they’ve already made a lot of decisions that make a good solution impossible and I think we need to call out that problem an d get get it solved. 

Charles: So maybe the issue is that we need to go back to the W3C and try to get that data attribute to allow for 3rd party manuipulation of data.

Sina: that doesn’t solve the problem. If it was just data attribute we could come up with something else. The over all objection is that other decisions like no java script, that are highligy constrating any valuable accessible approach, beyond a hard coded string of alt text in which case there is no difference between now and 1999. So we’ve got to get some way of incorporating MathMl or something similar in these things, even if it’s not what is being used for visual rendering. There is going ot be a separation between what is used for visual rendering and what is used for the level of accessibility we wish to facilitate.

Jason: I also think the general patent of the problem is people painting themselves into a corner. We need to raise awareness of that, because it happens in software deveklopement and elsewhere and I think we need to do something to avert more of that. 

Charles: I appreciate the feedback and I agree. I think we will try something at bentech to see if it works in EPUB and see where we go from there. It will be sometime up hack with CSS off screen for the MathMl. It might be something twice, we’re not quite sure yet, but we’re going ot try and do something because the appropriate solution will take a few years and we want to come up with something now that publishers can use. 

Neil: If they put the MathMl somewhere such as a data attribute, it can be transformed to the approporiate thing for people who need the accessibility. 

Sina: that would be true if JS was allowed.

Neil: It won’t work on a kindle, but it c coculd be pretransofremd by Bentech if the information is there.

Sina: that raises a great point. If your solution is looking to be Bentech specific then why don’t you jujst do it correctly?

Charles: so we would modify our webreader. I will talk to Sue-Ann. 

Sina: we can take that offline

Jason: I’m happy to be a part of that too. 

Charles: thanks guys, we’ll reach out to you and make sure we’re on tehs ame page and to figure out the right way to go about this. Next, there was a reminder to fill out the Diagram survey. Thanks to those of you who have done it already. I know it has some issues, and this is a learning process, so we will use what we have now and then we’ll make it better for year two, so I spoke with Lisa before this meeting and we’re both extremely excited about the responses we have, over 20 now, so this is really good stuff. If you ahvne’t filled it out please do so. 

The drag and drop universal design update. We have a new group and we are going to be setting up some meetings in the next few weeks to take the simple drag and drop case and do a deep dive into that, trying to come up with some generalities. Jason is leading the effort and Sina has a lot of say in it as well. Bruce and Wayne are also really passionate about this work and I think we will have something great come out of that sub group. Next is CSUN. There are a lot of things going on at CSUN. Most of my talks are Friday afternoon which is too bad, but what I wanted to mention for this group is that on the Tuesday before CSUN starts we are going to have an accesasibility interactive code=sprint co=-sponsered by DIAGRAm and McMillan Learning. I will be reaching out to a number of you to see if you would like to participate in this. We did something similar last year with Math. So I’m looking forward to expanding that this year. Drag and rop will be on the table as some other things that Mcmillan learning will want to investigate because they want interactive widgets in there pub books. Any comments, questions about that?

Jason: I suspect that me and Mark will be at CSUN. 

Charles: And Mark also mentioned he might have another developer as well attend.

Jason: we’ve had somr recent appointment to the research group and I don’t know what his plans are, but we will find those out shortly. 

Charles: I think I got a message from Volker being excited about this. I’m not sure if math will be one of these things, but it might be. We will leave it up to the group, leading up to it to determine what some of the topic areas will be. We’re looking at the rooms and starting that process now, so stay tuned, I will be reaching out to you all. 

Anh: If you were not planning on attending CSUn but want to attend the code sprint, we do have some funding set aside to help defray travel expenses, so let us know if that would make it possible for you to attend. 

Charles: the next thing on the agenda I have are machinr learning discussions we’ve had. IUi wanted to bring that up here.

Sina: Anh outlined an approach involving taking data sets of which there may be tens of thousands, but not tens of thouseanda and then using techniques like artificial inflation to explore the data sets enough to make them amednible to various machine learning solutions. She went on to outline an ensemble approach with different classifiers to work on different aspects of the problem. One thing does is this math identification, one then tries to transform it int o mathMl or LaTex. We talked on graph recognition, everything f orm flow charts to visual identification of graphs determining axises. Coming up with a data set and starting to label things to have an end goal of a tool or plug in availabl to a student so they could extract semantics from them. I brought up the idea of a data set being published. Machine learning researchers like being able to compete on benchmarks. There is the concern that some of these images could have image rights issues, so we would need to be cognicent of that. 

Jason: If youi want to create some time of constitutuion fr machine learning and neural network designers. You could set oout to create a royalty free data set. If that is the best avenue for getting on going improvement than why not?

Sina: I can make introductions to Shawn Kane, he’s a personal friend and doing machine learning.
Richard: Did I mention the projects that AI2 did?

Sina: You did. You prompted me to remember that Bruce said he was thinking in 2017 of revising some of their old bar charts recfnition work . this is work they had done on label identification and autosumeriztion, so it would be nice to see where Bruce is in the Spring with that stuff. 

Richard: I think this problem of general image understanding and looking at a smaller subset of images, I think is a great problem for lots of people, and the suggestion of a data set would be very valuable.

Sina: I would love to know that. If we could have a good data set on this stuff, that is not artificially inflated, but well lableld, then y9u open yourself up to being able to test a whole suite of solutions as they come out. The other issue that was discussed was, work grabing scripts of motion pictures and doing alignement for captioning and using starge notes for automatic generation of audio descriptions.

Richard: There was a talk from a woman here, who was already partially solving it. She has access to scripts, and scripts have stage notes and those can be used for automatic audio descriptions for movies and tv shows, not just videos on youtube.

Jason: I’m very interested. One of the reasons is that I think that if the author has access to these tools and have preexisting materials that need to be made accessible they are in a position to correctit. I’d be interested in any proposals or work thatd done to integrate this into authroting processes. I think that is where is has especially strong potential. 

Sina: Look at Youtube autocaption, they’re horrible, but their time sybching is horrible. They will get the captioning somewhere else and then have you tube to the alighment. 

Charles: Next on the agenda is what next, is there anything new in the field of accessibility we should explore further?

Richard: Next week is computer science education week which is getting bigger and bigger and there is a site called hourofcode and there are over 150 things to do and many of them are accessible, though most are not. I pulled out one that is, the quorm language one. It may be the only one that is screen reader accessible. There are these big trends going on, there’s a new framework for k-12 computer science education. It’s a very great place, there’s a lot of job growth. We should keep abreast of this, computer science for all consortium, we can go down the road about worrying about other things, but things can pass us by if we don’t stay abreast of other things.

Sina: What’s interesting to me is that in the CS education space is blocked java languages. The more visual way of teaching cimputer languages with blocks. I’m trhying to not be too biased. So the idea here is you’re a fourth grader, your classmates are dragging blocks around and you’re using a screen reader and you hear “panel blank”. So there is some work being done making this block level langauges accessible. It’s important along three axeses one it’s not a barrier, two if the toosl are made accessible at a younger age it allows students to participate in the creation of their own assistive technology, and then the third is the participation of people with disabilititlies in the assistive technology in the first place. 

Jason: in that casem tehr are physical real road block tutles that can roll around the floor, and I’ve heard they prove to be effective educational tools for people with disaibilitites. So there are interesting approaches and new ones that can be explored. 

Richard: My student Lauren has taken on the tasck of trying to make block languages accessible on android devices. 

Sina: I’m happy to talk with her.  WeScheme and I have been working on an online blocklevel language and we are in the process of being full accessible. It is open source. 

Neil: My kids went through classes with Python and Java and they’ve used IDEs, are the text based IDEs are they accessible?

Sina: they can be. If you’re using on Windows with NVDA you have a reasonable experience. In windows for native IDEs equips can be an okay experience, it’s doable in concert with JAWS and NVDA. Visual studio goes back and forth, JAWS would be your best bet there. It’s so version depended. 

Jason: Sll the Emax tend to be. 

Sina: I think Orca with eclipse and gnome on the lynex side. And we shouldn’t leave out apple

Sina: It should be pointed out that Quorum has been aligned with Computer Science AP and IB, so if a student is using Quorum they can use all the things in the curriculum. 

Richard: Anyone can use Quorum. 

Sina: For the scientists on the call, it is the only evidence based programing language in the world. My to-do will be to send you guys the WeScheme stuff. 

Charles: Any other topics or things we should be aware of?

Alan: I’ll mention something. At the IDRC in Toronto we’re working on a project as an intergration domain technology. I’ll send a link to it. We have a video showing the use. It’s a way of connecting together different arbitratry technologies over websockets with the goal to make it easier to build on the fly interfaces or new form accessible technology. 

Jason: I’m also interesrtested in the potential for people with cognitive and learning disabilitites. What I’m understanding from the standards is that there can be different designs of the interface that are difficult to incorportate as straightforward simplifications to the already dsigned interface.

Alan: that’s one of the problems that Nexus is meant to tackle. We’ve done some expermiemntal with Phet and their Sims work and how they can receive information from web sockets and wiring up to interfaces. It’s kind of a model transformation oriented message router so you can wire things through declaritivie language and they can talk to each other in a way they can understand without knowing what is on the otherside. 

Sina: I got in to this ten years ago and haven’t touched it sense. I’d be really interested in talking with you guys more about uthis. 

Anh: I’d like to throw out that the Phet folks will also be at the code sprint so if you dive deep and want to work on something together there is an opportunity there.

Sina: I do think that AR needs to be a subject. Some discussion down the road. I tend to agree with aplle that VR will slowly evolve but AR is where we are seeing more innovation and people using it that aren’t developers. 

Charles: thank you Sina I will note that to make that a topic. Before we run out of time I want to mention that next week December 12 at noon pacific we will have a webinar hosted by DIAGRAM with Madeline Rothberg presenting on accessibility metadata. We will be sending out links to register and it would be great if you could all join. It’s going to be really interesting. For our next meeting I’m thinking sometime in the beginning of February. 




