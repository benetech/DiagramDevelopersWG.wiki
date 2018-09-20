# Developers Minutes July 31, 2018

# Participants
Charles, Sina, Neil, Jason, Richard, Tara, Glinda, Alan  

# Agenda

1. Status Update on Extended Image Descriptions and Accessible Math EPUB Textbooks
2. Math coloring algorithm to help Dyslexic (from CodeSprint discussions)
3. Next Steps Speech to Math (from CodeSprint inviting Arno to join the discussion)
4. CodeSprint Update and Next Steps
5. Next Year's Code Sprint Location / Logistics / Themes etc.

# Chat Message

* Richard Posted, Book Title: [Dyslexia and Mathematics](https://books.google.com/books?id=875VD5ii8bkC&amp;lpg=PR7&amp;ots=c2kjI_q-Ni&amp;dq=dyslexia%20in%20reading%20mathematics&amp;lr&amp;pg=PR4#v=onepage&amp;q=dyslexia%20in%20reading%20mathematics&amp;f=false)  

# Zoom Recording

Here is the [audio Zoom Recording from our meeting](https://benetech.zoom.us/recording/share/CIzSe9_GwfizUKinIGBHZfFQzmabFlNKir2DvcndtuewIumekTziMw)

# Discussion

**1. Status Update on Extended Image Descriptions and Accessible Math EPUB Textbooks**
extended descriptions test book was reviewed in last TIES+DIAGRAM call and it was approved.
The MathML test book is in final edits
Both will be released to the 50 testers DAISY has procured, and testing will start on August 8th.
The results will be included on epub test.org and possibly math support finder.


`NOTE: this meeting was recorded and this is an automatically generated transcript of what was spoken with some minor editing, this is still a work in progress`

**2. Math coloring algorithm to help Dyslexic (from CodeSprint discussions)**

Richard Ladner:

Kids is to color code them. So you choose opposite colors for
Free and you choose opposite colors for the two in the five and 699 and so forth and so you do this on for grounds are you do this on backgrounds. There are some things like a minus sign, which is then
So they wanted that Bolden and colored make it stand out more. So there were a number of things like this.

That she had and and senior was great, trying to pick through this. But what happens to this. 
It all depends on what the characters are in this in the string and the order they occur, she actually did not want them to be always the same, because you wanted the kids to learn.

To actually eventually read the symbols and not read the colors. One of the kids was there. And she said, Oh yeah, I see the colors first
And then I finally see the symbols and so they're mixing it up and she also said that eventually they've learned to read symbols themselves better, but this was a really good way to get the kids started.

So it turns out very few soft I tried actually creating the example and its various pieces of software.

And it's surprisingly difficult to get any piece of software to do the coloring and holding and so on, because it's not really something you do often with math. So that's gonna be an interesting challenge and on I'm talking to you, too. 

Want to get this eventually it
So, That's Algorithm.

We got a good part of the way there. Are interesting challenge because Expression.

So there's only a few colors that you can use. So we pick the most difficult ones, if they exist. And then you pick the next level. If they the most difficult ones don't exist for coloring. So it's it'll be an interesting challenge.

Wonderful. So you kind of
Just to make it clear that true symbols that are really different.

But good recursive So,

That could look and also Other symbols matters as well. So if you if you recently used a particular color in your act of this ambiguity of those two symbols and then that affects the next color choice you make A symbol that is proximal to those two simple, even if it is not participating in the, I look like you challenge, right. So if you have like open parenthesis X minus five close to the x minus one . That's where stuff like this or maybe I should have said experts one power.

Density stuff like this comes up where you, you now have multiple colors you're trying to juggle the bolding versus not building is easy, but the multiple colors and the foreground versus background actually matters, based on what what decisions you've made before
Yeah. So as I was saying it's not. It is not always are agreed.

Neil

You don't have a three. You don't need to
And algorithm like the chicken with musically. I'm sorry.

I was asking other other people that are doing something. So there, or is this an algorithm that she came up with.

Neil
I think, 
Is an algorithm. She came up with. I have seen
In a few papers on dyslexia, but I don't think people have gone
She came up with.

Other approaches that have existed out there. Yeah. And again, Neil.
Is for people with really severe dyslexia. So I think in normal dyslexia. You don't have to be so.

Strict with the color contrast and so forth.
I think the standard remedy is to highlight as read. But this is, you know, the student reading themselves and
Trying to help them to send me if you

The other thing is
Dyslexia Special fonts help

But the and so there have been some arguments about whether those special plans really help or not. But the one thing that all the studies that I've seen said is that metallics are really bad, which of course is what all the variables are in and Matt so

That might be another thing to actually talk about
What to do with Our posts, but probably want to get rid of the
For this case.

Neoclassical question. Yeah. I was wondering

Richard:

Whether any of these papers about reading, math at all, or no, no, that's one of the papers does use computer my computer monitor
Math, but it was all about text. So it wasn't really the computer monitor
So yeah, I haven't seen anything at all studies.

With fonts and dyslexia. There was a study that Stephen noble
 I forgot his name. Somebody else
Was involved in in Kentucky and what are the things they saw is that the error rates when reading, math were twice as high as when reading text.

For dyslexic students, so it is definitely a problem to remap I think it's because it's denser and there's not as much
Context for kids to pick up on. So they make more mistakes, but I haven't seen a studies as to your actual fonts and what's useful. And again, the algorithm that Jennifer team up with she's never done testing on it. It's just based on you know what she's found worked in the classroom.

So, I guess it would need human studies. Yeah, yeah, yeah.
So maybe if you're looking for a study that Richard, that's something you could do.

For A graduate student who wants. Who needs no so like basically experience now would be Probably aren't you a pretty reasonable study that said out from during the course of a semester. And actually, you know, run with a non trivial number of people. I guess the major problems in the identifying although Easily. How could this story has folks already identify as having this
Together this study, I would say.

Hi this is Richard again. My, my main issue would be that really math is is nothing like reading, you know, straight, straight text because it's a lot more holistic
Mathematician and in my earlier life and definitely don't read Math. I mean, in the same way I read text at all. So that really different animals.

One of the points that I've heard made in the
mathematical notation is that there's a lot of interesting things to think about in terms of exactly what Richard says about like you read it kind of holistically, similar to the way that you read a chart. So there's a lot of the same kind of accessibility consideration in my Color schemes.

There may be some things, some sort of like potential entryways into thinking about how color might interact with people with the accessibility of mass

Through some of the studies that have been done on colors for accessible info graphics and things like mapping that might be an interesting lateral keeps tool.

Really interesting to do a study in the Access to people who self identify as as dyslexic through I Was at the access stem list.

Difficult to build something that people I'm almost imagining
cometary tests for your kind of are given sort of different sets of colors and different sets of fonts in math ML and
Possibly with some refinement from your side like a better, worse type thing. Get some data about kind of like what works well for people who identify as dyslexic in terms of color font.
And similar for simple mathematical notations, because you can actually validate, something like that. Like if someone says this is
Free plus five plus seven. And I'm absolutely sure of that in there. Correct. To like that. There's admit that could be some interesting things that could be in terms of almost like crowd sourced study

Yeah yeah
Actually is a platform for cloud based studies like this.
And We have my students for together a lab in the wild study about listening rates and will use, you know, the IOS, the
Screen meter.

Voiceover voice for that and and we're able to ask questions like are you blind or use a screen meter, blah, blah, things like that. So we can distinguish different kinds of users. And I think we have hundreds of blind users who have done this. I don't have seen us done it.

Yeah, so I don't know if you got 100 or not.
So there are platforms that might be interesting.
Longitudinal Study about any, any kind of kind of human interaction thing that's pretty simple and can be tested fairly quickly.

I like that idea.

I just, you know, I find myself struggling a little bit with some of the compounds there because we're also targeting a population that's that has a correlative you know rate with numerical processing.

Sina:

And so it's like, is it because of the fun for you to get Frank was a or is it because you know your brain mixed up five plus eight to become five plus three. And, you know, that kind of thing, obviously, with enough iterations. You can you can submit some of those

Neil:

You just look to see whether there's an effect with coloring that helps or hurts. Absolutely. Yeah, absolutely. You know, I think that would That would be really, really straightforward to do some
In all seriousness, do you think there's like a opportunity here for just an undergrad.

Project or something along those those lines, maybe just like a research credit for for a semester for someone over you would you would you recommend you know reaching out to to see if that would be of interest.

Richard:
Possibly, yeah, you know,
I don't have as much contact with students right now. Yeah, but
I can pass it by some of the ACI people, there's one person in
At UW who does a lot with dyslexia in the speech and hearing sciences area.
They might be interested and cool.

Charles:
You to just because if we're getting echo from your, from your phone connection. So be aware of that, if he wanted to chime in. Anytime.
The other thing is, I forgot to mention this discussion is being recorded to help me.

Write the notes up and then you guys can all come and listen to it if you want. Afterwards missed the first part, which was on my image description and math discussion, but I can have that in the notes.
And actually we might even have a university that reached out to us that we worked with in the past that was asking if there was any projects that they could work on this coming year. So we might look into that. I'll try and find that email again.

To, to that end, we can obviously generally images and
See, you know, The for purposes of the test, Neil. Am I correct in understanding that part of the difficulty here is just straight up targeting of individual characters with any map them out context as it relates to address enough

Or do you actually feel good about that caution and you have control over Bolton out both the background color and foreground color. At least I know, I know there's a lot of other things. We all have in our wish list for CSS.

But are those three things at least foreground, background and boldness, or those that needs to doable right now with CSS and methanol.

Neil:
Yeah, the question is the renders or not.
have issues with them. I mean,
I had a lot of trouble coming up with something that will allow me to do the example because they all funky with with various things color is kind of a last ditch into a lot of things and
bold face and not bold faced lie to change their algorithm. So yeah, there's this there's this bugs that kept coming up.
We go, we've generated as an image for purposes of the study. Yeah, yeah, yeah.

And possibly even if not
See no No cloud and methanol, kind of as a p AMP G.
P AMP G or a geographic output mode. So one of the things we could potentially do is if

We could pass him the color values as part of the URL to never know cloud in at least they can still be programmatically generated, it's just Right, so

**3. Next Steps Speech to Math (from CodeSprint inviting Arno to join the discussion)**

Charles:
Next, next agenda item is next steps on the speech to math and the code sprints.

Here too slick and, you know, if you want to get maybe an update and and we can go from there.
Arno 

Telling you know Who is the Head of speech recognition and machine learning at Mozilla was at the code sprint. 

Unfortunately, the morning he ended up spilling coffee on his computer which put us back a little bit, at least on that question, because I think he had all of the models and His machine. Now, there were a couple of things done with speech them out in the good spin one was cortex project where they were taking speech input format passing the through to Wolfram Alpha some very much, you know, Siri style. Right. But there was a very key.

Distinguish are here with a beast. I found to be quite nice. And that is thankfulness. So if it remembered your previous results.
And then it would store that as answer one right and then you can see things like results. One time six right and will multiply

These kinds of things are really helpful because they're just forms of cognitive offloading which if you are an ice free user of math.

Instead of really, really, really big deal because that's just part, other than really sitting down with a braille writer or your own kind of syntactical notation and no pattern.

This is a very challenging. So anything you can do to to hit this level of sickness that computers. Great. Now, that's, that's one aspect of it, which was he just speech in and manipulating mathematics, etc.

The original intent at least another project was to build a language model for mathematics.

This came out of work because I wanted to do math to
Text discussion with like Neil and and some other people and and you know we were thinking first originally. Okay, well we need an acoustic model and Voices and all these other things. And after talking with Kelly, you know, the arrangement was more like the idea at least hypothesis is, look, we don't need this stuff. Let's just use the existing Really good powerful billions of rows of data fed acoustic models that exist for the world right now, of which Mozilla's is one and then From there simply turn the knobs are afterwards to make the output not be too.

For example, texting or dictating into an email, but rather for the output of mathematics. Right, so you can make things a little bit more regular expecting and needs. And there's all these challenges to work through along the way. Are you going to, how are you

What are the implications there. And all of these So the other addition to the story is that are there is an Out Denmark that Nina, who's also interested in potentially contributing to the solution as well. She's finishing up her master's project right now in information technology and linguistics and so we need to send me know following up Charles you Neil, me and Kelly and anyone else who wants to participate on that project, just let us know. But essentially, I'd like to set up a call in the next couple of weeks here.

So we can get some more momentum on that because Neil provided. I don't remember what it was, you know, something like this examples, but if you 10s of thousands of examples of math extracted from books to Kelly. And so we're hoping to build language model.
And I set out to do.

Charles
And again, just to bring everybody up to speed. It gets you are familiar with the project. I guess I should have started with high level overview

The basic premises. Very simple. We wish to be able to speak to a computer system and have properly formatted math.

You know Grammarly structurally semantically correct math appear on the screen. And this is incredibly important, not only for someone who can't use their hands or maybe has some other type of physical obstacle to entering into mathematics with the keyboard and device, but it's so helpful to folks who might just have other accessibility challenges using map software because if you think about my going and finding the fraction symbol. We're going and finding the longer You know, similar to to enter those in. If you can index that by voice, if you can just say in wildebeest to procreate math appears on your screen. That's a really big deal, even for somebody, let's say, blind, who could Internet Information and But then immediately we get the math that they're saying on there bro. This way, and they're able to actually things in a much more meaningful way. So that's the, that's the premise behind why we're interested in this problem.

Neil

Yes, 

Richard Ladner

Did you consider editing the mouth as well.

So, not for purposes of this discussion, just because this is language model building and getting the map, you know, to get just appear on the screen. And once you can do that. Obviously, editing, then becomes programmatically reference

There but I will say wholly different discussion, the editing in conversation is something that's been happening multiple times in the context of It's called instead of Galois

Math share is the Benetech project that's making the map editor. So obviously, if we have a language model, Richard, what would be cool. And this is definitely a, you know,

Hypothetical but but although I say it, which is that you could then imagine that you could in the browser do the speech recognition results already got that working

And you could then output the math into Neil's editor. We know that that's possible, because we actually proved it at the workshop where Sam Dewey and oh, who, who was it from, you know, who is it from the other company would be

A graphing calculator online.

Yes, it does. Most yeah and so we're Sam from pure said and I forget the gentleman's name from demos were able to communicate between their systems through Copy, Paste based on JSON, so it is it's conceivable that you can actually see and have it appear and master and then be able to manipulate

So there are some some some options there but like Richard when I think of editing map, I would like to take this to a whole new level which is can you address portions of math.

And not anecdotally colloquially, like the numerator of that fraction and replace it with the denominator of this batch right when you're doing like a crisscross method teaching people

Things like lowest common denominator and stuff like that. That's what I'd love to get you eventually, but to me that's like a Phase two or three I don't know. That's what you were referring to. But that's, you know, that kind of that Richards, I think, alluding to is it's very difficult to go and go backwards and find the inserts things here are cross that out because where it is, is you have to somehow have a way of locating
I think the first step is we actually have to get reliable important
Talk about it.

That's more doable than it was five years ago because at least me now have idea even if we're not using it underneath like chunky. For example, right. So like you could say.

OH x plus one. And then, you know, you know,
One times by my industry. Yeah, that's the one a call that quantity one, you know, that kind of interface that kind of like mixed initiative, I want to some sort of approach to Matt.

I think it's super doable for something from Africa, you know, from me i. So, I think you could do that, navigation, but the random access, which is what you really want it.

Is harder. I agree. I agree. I just, I feel like if we have it there.

Then we can do really creative things with enabling other researchers to come along and say, hey, I came up with this cool addressing scheme for how to talk about the different parts of the equation is someone who can't see it.

Let us that, you know, but we just need to face infrastructural things done.

And I wanted to give you guys an update from the aim workshop that we had on Charles

You know we we identified some things going on that could help us in the W3C working group.

And Jonnie and myself and Peter And others were on a accessibility math.
Call and on Monday, and that that group gets together every two weeks.

Were potentially going to be
They're going to look at on actually this week's agenda potentially
To see if they can start to get buy in from the are you working group.

On some of these new proposed ideas.

For mathematics in ARIA and the one that
Sort of fell off the radar was raw math Rob braille input.

So don't do any conversion
And that one. They were saying that they wanted to push off until ARIA two point O, which is like yours out

Because there's right now working on audio.

And then, you know, then there's 1.3 so this is even past that. And so I commented on the Github issue that you know we want to see this a very important for the work that we're doing in mass share

An implementation. I'm sorry, but the frustrating part about that is, there's plenty of things in our area that have been there for two years at a standard or hasn't given so much To solve. And this one already had buy in from Glenn from jaws and Nick for, you know, Jamie. Jamie from right from it. I hope we can

I think so as long as people then, Jonnie said we need people to comment on the issues.

I'll send that out to them copy all those folks that were on making me. Can we work on getting that also sent to the people who weren't at the workshop, because the

In continuing that kind of conversation and mean that's 30 to 50 people that could comment on it. And then, you know, yep. That would be really meaningful. Yeah, the one that's going to go on this week's agenda is being able to sense different text to the Braille then to the And then I forget the third one, but
Jonnie, a little bit of energy me I Oh Jonnie, a little bit of a
People work. I need to be part of those meetings.

Experts are finished out
Right. And you actually have that those
Recordings.

Which we need to renew about because remember the video, but we need to get those We need to get those finalized. So guys,
Tell you what we're talking about.

Some recordings with Charles
Favorite or wherever this play and laptop behaving in the way that we want. And the reason we were able to achieve that is because make was at this AIM workshop

And so he got us a Special Branch and and yea, that actually implemented in pretending that this was part of the staff and so
Show you know some of the power that you get by implementing some of these features that we're talking about. 


Charles:

So I believe both now officially supported. Which one was that I'm you.
Know destruction. Okay, well description. What was that for, you know, instead of radio button. It says like old because you're describing the rule. So the role name isn't really close to roll, you know,

Well, cool.

Oh, and the other thing that came out of that accessibility Task Force for math.

Is that
Jonnie basically wants to add new rules properties.
To format. And we're going to be coming up with a vocabulary of terms that could be applied to not only math ML, but any type of math on the Web, potentially 

Sina:

how whatever form that
I have a lot of mixed thoughts about that because that is
I don't know what that buys us right like I understand why she wants it, because for her than gets mapped into ATK and go on and so forth. And, you know, she can just basically follow her same
Pattern for reading about them to lead math. I understand that.
But my concern is that math is actually to go back to our previous discussion rather holistically and ARIA isn't and so you know when when you say "The quantity X plus two and quantity quantity y minus three and quantity. I just, I'm not sure how that's like what the thinking is there in terms of
Implementing the trolls and the. Now, once they are in as all different roles or. There's just, there's a lot there. Seems like a state. So I'm a little ambivalent about

**4. CodeSprint Update and Next Steps**

Charles: we are quarter to, so let's move on to the next topic if we are finished with this. Any other last minute on the speech math.
meeting him at. Let's go, let's go.
Yeah, yeah. Okay. Next on the agenda is our code sprint update and next steps. So Yeah, we had a pretty amazing code sprint there with over 50 Developers designers end users, teachers, students experts accessibility experts that all came to the Bay Area and and thank you for fuel to you that's on this call right now was a great we had like over 20 proposed projects and well over a dozen
Actual projects that got worked on that that weekend and
We actually had a lot of real demos that were complete by the end, which was just amazing. So hats off to everyone that did that. And from the feedback that we received.

Everyone just was thrilled and had a great time and thought it was just very great use of their time they felt that the quality of the people that we were able to

To get to attend to this event was just top notch. A lot of experts and people were engaged and we're there was so many different side conversations, it was, it was pretty pretty incredible.
Sina or Neil. Do you have any comments, add to that.

Sina:
No, it was, it was awesome looking forward, you know,
We talked
About just some logistical things I'll just repeat those here, which is that, you know, we were thinking that on Friday we move the Saturday morning stuff to Friday.

And that way, everybody gets to know one another and pitch projects and do all of those kinds of things, maybe have like a meal or drink or something and then Saturday morning you dive directly in your game. Start Friday night, if you like, but Saturday morning full days.

That was kind of a similar travels control. It's just that there are some states that Friday evening so we can dedicate more at least 50% for Saturday to
Work on various projects that would be my one
Yeah.

I think, Neil.
Everybody agreed. I mean, the two days was much better than the one day and the previous yes
Yeah, that's good. Good feedback.

Charles
Is now what I was planning on doing is, we still have all of the Github repositories.
That everyone's still has access to
And I'm probably going to go start sending once my schedule clears up a little bit, trying to finish off years three here of the Diagram Center on lot of last minute things that needs to get done the accessible code repository.
And accessible accessibility wizard for publishers, which actually to let you guys know we're probably going to have a custom Google search.

Page Setup that's going to go into specific
Data database basis or like the DC knowledge base.
The diagram, best practices and have specific so it'll be a very focused.

And we're, we actually have a meeting set up with a number of different publishers and conversion vendors on next week, I believe.
On to discuss Southern markup of this and see if this is something that they could use will use. And if there's any improvements as well. So all things I'm working on right now.
But for me, I'm as I was saying, Go to through the code repository from the code sprint.
Contact everyone to find out if there's if it's in a state that they're happy with, and
What next steps need to happen in each of them or they feel like they got as much and should we, some of them might be actually end up into our code repository accessible code repo.
Link to and others might, you know, be continued on in the next
And I'll probably set up a bunch of links from our developers wiki to the different code repose with a brief synopsis of what each of those repose are and what

I think that would be probably helpful for everyone.
So that's what I had planned for with the current code repositories. Are there any other

Richard
Just quickly, I don't know if I have a link to that Wiki, you know,
Is that set that around or how do I find that yeah I'll definitely send it In the when I send out the minutes. Okay, I can do that you're referring to the diagram wiki diagram developers wiki. Yeah, yeah, yeah.

I would like to see what the projects word for that code spread. Yeah, yeah, for sure.

Jason just made up.

Nine minutes to spare.

**5. Next Year's Code Sprint Location / Logistics / Themes etc.**

All right. We were just talking finishing up without the this year's code sprints and I was just going to ask about next year's code sprint.

I believe
Who was that that's mentioned that there's a Code Sprint happening this fall.
Bruce Walker GA to align with the chemistry periodic Table celebration.

Yeah. Um, so yeah, there's no diagrams. Not sure where you know that's something that will be looking into because it is getting pretty close to that time we need definitely to schedule these foreign in advance.

That's what's has, you know, that's an option. The other one is, I know that ETS has been talking about potentially doing a code sprint than the East Coast, I'm

Jason
Around the time of local Accessibility Awareness Day.


Charles:
Oh, is that when is that in May. Yes. Yeah, so that's a possibility for sure. I know that we have next year. We also have our diagram face to face.

And we're looking to see when we're going to be scheduling that and I don't know if it makes sense to try to attack on something before, after, something of that nature is face to face will most likely be in
June here, or we haven't decided that yet, right there, face to face, will be in the Bay Area. Okay, interest.

Sina:
Just the idea being, and I need to talk to colleagues about it but
The states in discussion of possibly organizing some seminars and events surrounding level Accessibility Awareness Day. So if this could be one of them, then they could be additional seminars and opportunities that will sell attract interest in anticipation
Good. As long as it's, you know, Sina

So it's not one of those things where we're trying to hold the hackathon during
Because there's oftentimes other commitments, people have our seminars, they want to go watch or something like that. So I need to be like associated with it.
Before, after. Yeah.
Yeah, possible to so yep

Charles:
I know that having it here in the Bay Area was, you know, we were able to get a lot of
local talent from from Microsoft and Google here and the Facebook.
Was all well represented
But in Stanford, actually, you know, so we had definitely some students and professors who are able to come in and join us and, you know, so we'll have to see.

Something, and I know that you know ETS has some ties with some universities near you. So yeah, so we could definitely will talk and
You know, but would also so that definitely sounds like a Friday night, and then Saturday, Sunday for sure and and we can all start thinking about central themes and what
You know, start thinking about Central projects for for that as any you have any potential in your area. The moment for next year, not, not yet. You know, we could you know we'll start looking again, you know, see if it's Microsoft's interest. Again, I'm here. Yes, volunteers that is that a Takeaway

I think he wanted before
We haven't managed to get it going, but
I know hacking in charge of accessibility is very interested. So I suppose you can effectively say it's it's everything short of
A commitment at this point. Yeah.

So yeah, we know that he is interested in a matter of just, you know, scheduling something and and then starting to see budget wise because they're being a number us from the West Coast having to

There and the like. So makes a little bit more, you know, challenging, but not not undoable or not. And it's obviously it's the same for those of us on this side of the US.

Pretty much equivalent. Yeah, yeah.
About the same.
I'm wondering whether you thought about what the
Interesting new development saw

Jason:
They use for see coming in accessibility and especially educational accessibility over the next several years in compiling the diagram it forward and which you think would best the secret to a couple of days of intensive prototype development.

Have a number of different ideas. But I'm thinking that, you know, some of these are really to to
Muttering app like a AR and VR and know that there's a lot of. There's a lot of buzz about that. But there's a lot of things also that Potential to, you know, there's
The people who come ready to like if you want. You want to be are here stuff at the different senior
Developers to reach out to potentially, you know, then maybe more.

We're like brainstorming ideas.
Figuring out
You know, figuring out team from from there I am pretty excited about some of The stuff that's been happening in that space just from like an IOS yeah you know
More accessible in
Montreal. Right, right, right. Yeah, no, I know that Microsoft's doing some work there and

You know, a news article about their work.
And then, you know, I know. Chemistry accessible chemistry is starting to

Like could be another potential so
You know,
Around here with Jason
Sees the tears so
Yeah.

All right, well, we have a couple minutes left. Any other updates from anyone or anything else that anyone like to say before we wrap this up.

Richard again.
Keep quick one. One is that
Microsoft Research has just initiated just last month, something called the ability to Lead by Mary Moore's so you know they now have, you know, an identity within Microsoft Research excessive he has an identity there. So, um, I think that's a big move because it hasn't happened in the last 25 years

Second one is, many of you know Judy Brewer. Yeah, yeah. So she just she is the winner of the outstanding contribution award. So that was just announced this week.
Or maybe last week.

And then the final one is, I'm in October, there's a third
Computer Science for all Summit, which is going to be held in Detroit.

And I've been working on this project for a while but it appears that this is literally an accessibility is going to be a theme for that see us for all summit, I really thought yeah so you know after, you know, the sort of there just developing a summit now.

But they they want that to be one of the themes, you know, sort of a, you know, reaching the 7.5 million K through 12 students who have a disability in the United States.

Richard. Can you send me a struggle blurb. And then the links to 
that because I'd love to put that in the diagram report for the decoding.

Which one after the
That summit that's happening in. Yeah, I can tell you the date so that, but I can't you know this. The themes are still being worked on, you know, sort of,

That's fine. So when is the report, when are you gonna write the report. Well, the coding chapters done but it's going to be like the end of this month is when it's, you know, you know, October August is when we're going to publish it. So if we can add in

Probably. Probably not yet. You know, I think it'll be next year's report. Okay. Yeah, but you could add in, you know, the MSR
Level, the team. I think that I'll send the link to that and the Judy Brewers outstanding those can be added, I guess, but whatever. Yeah.

And I'll also be sending out links to the different diagram report chapters and if anyone has like to give us some comments on that we would
We're going to be looking for feedback on that. So if you have any expertise in any of these different chapters love to get your feedback.

And we'll be sending that out and about a week or so and then we turn around time for for the reviews from you all. Before we actually published the whole report. So look forward to that.

And with that, we are at time. Thank you everyone for great great meeting and will be
holding these notes and then we'll also be sending out the link to the audio recording of this
For everyone
Yeah.

Thanks again everyone, and we'll hope you have a great rest of your weekend summer. That sounds awesome. Thank you, everybody. And Richard. By the way, my email you about the Summit.
If there's something we can do there with corpsman everything. Well, I think comas involved for sure.