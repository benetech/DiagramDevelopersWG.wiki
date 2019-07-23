# Developers Minutes July 22, 2019

# Participants
Charles, Bruce Walker, Sina Bahram, Alan Harnum, Matt Nupen, Evan Yamanishi, Jesse Greenberg, Glinda Hill, Jason White, Michael Kauzmann, Jesse Beach and Neil Soiffer

# Audio Recording
Here is a [link to the audio recording](https://benetech.zoom.us/recording/share/hK4eTg5jCvvnwn1nPcNc4J1GwSFboQbnyLpO2AaFQdGwIumekTziMw) with auto-generated transcript

# Agenda / Discussion

Agenda
## Code Sprint Recap [15 minutes Charles / Sina / Evan]


### [Zoom Recording of the Hackathon](https://benetech.zoom.us/recording/share/EDB0Pi3w4KifoClX9WSr0LbV98eehmNqI-OaGpIyIkqwIumekTziMw?startTime=1558044061000) projects
### JupyterLab/Phosphor
[Phosphor Github](https://github.com/diagram-codesprint/phosphor)

Charles: At a very high level, we had three projects working on different aspects of making the Jupyter project accessible. Sina was involved in most of those. The work done was born accessible so anything added on moving forward would be accessible. A pull request has been made to Phosphor/Jupyter Labs for that code.

Sina: I think it's important to follow up with them around strategy in terms of inclusion. The big thing on their plate in terms of energy and timelines was a major version release. I am trying to remember if that has happened yet, but regardless, after that release is when they want to turn towards dealing with some of these issues specifically the pull requests, and then more generally looking at the UI as a whole. That was a conversation that would involve going for grants, private money. So I want to make sure we don't lose out chiming in on those discussions.  

Charles: we can follow up with them once that push has been made. 

Sina: As long as we reach out in the near future and get that on the calendar that would be good. They really bought it at the hackathon and have an understanding of what they don't know and they want to do it better.

Charles: that's a good point. I will take the action to follow up with Jason and the Phosphor/Jupyter team.  

[JupyterLab Github](https://github.com/diagram-codesprint/jupyterlab)

### Accessibility Conformance Testing

Charles: I don't have an update on this. It was a WC3 project that was worked on. They made good headway, so that was good. 
### Extended Image Descriptions
[Extended Image Descriptions Github](https://github.com/diagram-codesprint/ExtendedImageDescriptions)

Charles: This was great and we will be doing a webinar on this project specifically. Evan and Clayton and Matt and others worked on that and it won the best project at the hackathon. Evan and I want to work on it more to formalize it into a library to be shared with folks.

Evan: I have worked with a designer on my team at Norton to spruce things up a bit.

Charles: we have a couple of UI folks at Benetech who could also look at it.

Evan: Yeah. Thinking about it as a library the goal is to make it accessible and having a nice unopinionated look that allows people to style it how they want without breaking the accessibility. I am still looking into that. 

[Extended Image Descriptions Demo](https://diagram-codesprint.github.io/ExtendedImageDescriptions/examples/examples.html)

### Accessible Code Repository
[Code Repo Github](https://github.com/benetech/Accessible-Interactives)

Charles: Myself and Mark Hakkinen worked on this, our beloved code repository. We made a redesign and pop up descriptions of each example. And the color choices were recommended by a low vision student and the contrasts that worked well for him. We also added in a few more examples. 

[Code Repo Live Page](https://benetech.github.io/Accessible-Interactives/)
	
## DIAGRAM Report Update [5 minutes - Charles]

Charles: every year we have a DIAGRAM report with about 5-6 chapters. In the past, we've done at Benetech directly on topics that came from the DIAGRAM community. This year we asked if anyone was interested in writing the chapters and we had a number of volunteers, and we narrowed down the topics based on that. So this year we have five chapters written by experts in the field. Bruce Walker wrote on Sonification, Richard Ladner on Computer Science, Emily Moore on Multi-modal, Alan Harnum on personalization and Doug Schepers wrote on data visualization. It will be released at the end of August and then we will start in year 5.  

## Status of Udder-Math and next steps [10 minutes Neil / Sina / Charles]

Charles: I tried to get an update on some questions Neil had from one of our engineers. I wasn't able to get that, but from my memory, everything is stored in an AWL bucket so there is a database we have, so there might be some issues on how much of the math was spoken versus reviewed by folks. The last time I took a look at it there were only 100-200 spoken strings. So I would think we should try and get more people to do this.

Neil: Last time I looked there were 14-15 minutes of recorded math. I kind of fear the project is dying away. That it's not any one particular focus. We could use many more samples, but even if we get them we need to have buy-in to actually run them. So if people in this group could contribute some time that would be great.

Charles: Alex is planning on doing mathshare testing in the fall with a number of different schools and with various ages of students. Maybe it would be possible to also have each student say a couple of the math examples for utter math. 

Neil: That would be great, especially to have kids' voices.

Matt: I think that could work, but I don't know how often Alex is getting into classrooms. Last year he got into 2-3 classrooms.

Charles: teachers could just have their students go through it. I think we have some how-to documentation around it. 

Nina: I don't know about documentation, but it's pretty easy. You just speak the math into the mic.

Sina: The main thing is there is a glitch in mobile safari

Neil: It would allow people with physical disabilities to speak that math, so it would be good for Mathsharew. I would guess it's a couple of years down the line if people got on it. Maybe it could even be a little as a year.

Sina: Especially if it gets put upstream and have all Mozilla volunteers speak, which they said they would be willing to do. 

Matt: Yeah, I think it could be a fun thing to send out to our users. My goal is to be in the tens of thousands of teachers by the end of the school year. And promote it as something that could be a feater in Mathshare down the line and could help their students overall, even outside of Mathshare. It would be cool if there was a video or something showing what utter math is and how it works. 

Charles: We could potentially come up with something Matt if we need something for teachers.

Sina: And it would benefit the projects as a whole.

Matt: Yes, let's talk about it more offline. 

## What should the Developers WG focus on in Year 5? (What can this WG accomplish and have as a deliverable at the end of this OSEP award by Aug 31, 2020) [20 minutes]
### Logan Project (triple tap phone keyboard)
### Year 5 Hackathon
### Other ideas?

Neil: You had a goal at the beginning for the working group around a number of things in the repository. I think we are well past that goal. 

Charles: Yes, we are well past the 25 laid out in the OSEP award, though we have a stretch goal of 100. Now witht he new descriptions we have to add in more information, but the template is there so it's just a matter of putting it in. So that was one of the deliverables yes.

Neil: What were the other ones?

Charles: 
* identify as many areas that limit access to educational materials for students with a variety of disabilities, especially ones not traditionally related to print. 

Sina: you mentioned cognitive disabilities, to that end, what is the current status of some of the side projects that Benetefh has been talking about, like the AI project with Microsoft?

Charles: We just had a nice meeting, we had some interns this summer that have been working on Math detective which detects images that contain math and sends it to MathPix, after we manipulate the image size, color etc to get the best result. There was a pilot study that we did where we detected the math images, converted it to mathML and replaced the images of the math with mathML and had folks test the results in a web browser with AT. Eventually we will add this into Bookshare once we are happy with the results. So that is moving along so we are excited about that. Another part of that project was ASCII math and being able to recognize that and convert it to mathML.

Matt: we've been working a lot on the assignment flow process in mathshare. e have a new website that will be at mathshare.diagram.org. We have google sign in, google classroom integration, a dashboard where students and teachers can find the problems they've worked on an will add sign in for Microsoft and canvas. Then we will add in some more accessibility features like being able to embed videos into the top of the problem sets. But our big focus is to get it ready for how students and teacher would expect it to be at the beginning of the school year.

Sina: For video, I would look into Able player. Youtube isn't very accessibility friendly like you wouldn't have audio description or multilingual support. It would be nice to have a more holistic treatment of the mathshare program.  

Sina: Bruce, in your corner of the world or is there anything this group could help with?

Bruce: certainly there is lots that could be done. One is the possibility of adding sonification into Mathshare, and I have it on my schedule to talk to Matt about that. Second is the sonification sandbox, which was quite useful for students and teachers. It's written in Java and it could use some dusting off. Java has been updated and those updates broke some of the things in the sandbox. Two additional points one is a point of an update, Oistein isn't on the call, but highscharts nad I have been planning out a collaboration where highcharts will rebuild the sandbox around their highscharts HTML 5 graphing/charting platform. So that will be useful. But it would be nice to have the sonification sandbox dusted off. So that's one idea. I can get back to you on others. ur plan was to dust off what we have which is old Java native code as a first step. The second step would be to build la new front end probably in Python that would talk to or leverage the underlying sonification engine which is still in Java but doesn't have any interface elements. Highscharts has assured me there will always be an open-source or freely useable version and a version that can be extended. The ethos of the company has always been to make things freely available for non-profit and educational use. 

Charles: One thing I was thinking about is related to what Alan and also my self are doing with the personalization task force. We are working on symbols and how to have a webpage or document being enhanced with symbols for different words or phrases and how that mechanism will work. Right now we need some implementations and some tests of how this might work. It's using the datadash model in HTML. And then using the Bliss reference number because Bliss has just over 6000 words referenced. And also indicates the part of the speech as well. 

Sina: what is the front end of this? 

Charles: the top-level concept is to be able to take a phrase or paragraph of text and add symbols on top of the words for people with cognitive disabilities so if the text says "house" they would see a picture of a house on top of it. 

Sina: I have some code that might be helpful for you.

Jason: Question, what is the advantage of having it in a microformat as opposed to doing the syntactic analysis of the sentence? This way you are depending on authors to provide this information.

Sina: I agree with that. The objective makes perfect sense, but why the storing?

Charles: the initial thought was that "good enough" could be detrimental. 

Jason: You could still have some sort of annotation where good enough isn't okay. So you would only have to annotate rare instances. 

Sina: I thought this was a solved problem. Are you thinking a person would review? Because otherwise, you are using a computer to do this anwyay. 

Charles: The idea was to show an example 3 ways. One all human authored, the second with computers using AI and machine learning with a human going through and correcting it and the third was just a computer no human correction. 

Sina: I don't think the POS is where you will find difficulties. The mapping of correct images to those words is where you will see a considerable difference. It's worth doing I guess, but doing a quick Google it seems like there ar papers after paper saying the accuracy of POS tagging is really good. 


## Community Shoutouts (what is on your radars we should know about) [10 minutes]

Jason: I was at the XR access symposium took place in New York City last week. It was successful, bringing together, researchers and practitioners standards developers in a discussion, how to make augmented and virtual reality more accessible. I'm involved in some W3C activities sort of touching on that, at the moment, as well as issues of accessible real time. And it's quite clear that educational applications of some of these technologies are definitely on the way I read about one fairly recently that was using immersive virtual environment for language learning with artificial intelligence doing speech and gesture recognition, so Educational applications are definitely coming.

Jesse Beach: I'm working with a woman named Irene who is putting together the first accessibility themes conference in Africa next March. It will take place in Nairobi. She is trying to put together a hackathon with developers with disabilities in Kenya along with people are interested in the space. And as details emerge I want to share details to see if anyone is interested in participating. 

Bruce: That's great. I'll just jump in and say, Irene and I've been working together for 10 years And fully support this effort. I'll be going and encouraged diagram to to look at this as a legit.

Jesse: I'll have some documentation about the conference, probably in like a week or two. She's just getting it all finalized. Great.

Sina: We can also talk about some things they synchronously over email or possibly over Slack.

<discussed the option of using Slack, but thought it may be too much of learning curve for some and is not 100% accessible>

Charles: Then will just continue this discussion on 5th year work for this group in email.
