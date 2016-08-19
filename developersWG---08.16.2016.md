# DIAGRAM Developers Meeting Notes
August 16, 2016

## Participants
Charles LaPierre, Anh Bui, Sue-Ann Ma, Amaya Webster, Gerardo Capiel, Alan Harnum, Bruce Walker, Sina Bahram, John Gardner, Markku Hakkenin, Kyle Kleane.

Regrets: Joshua Miele, Geoff Freed, Peter Krautzberger, Daniel Weck, Derek Riemer.

## Agenda
1 Approval of last minutes https://github.com/benetech/DiagramDevelopersWG/wiki/developersWG---06.24.2016

2 Roll-call and those who send their regrets

3 Introduction of any new members.

4 Action Items from previous meeting

   * Update to Charter (Charles) https://github.com/benetech/DiagramDevelopersWG/wiki/Charter

   * Send Charles your github accounts to be given edit access to the developers github repo. (Everyone)

   * Send Charles any developers who have some bandwidth to participate in this working group (Everyone)

5 What New?  (Query the group to see if there is anything new in the field of accessibility we should explore further or keep an eye on)

   * What are the latest technologies being used and discuss as a group any thoughts on how they could be used for improved accessibility

6 Drag & Drop Universal Design

   * Sina recommends: https://dev.opera.com/articles/accessible-drag-and-drop/ live demo: https://dev.opera.com/articles/accessible-drag-and-drop/example.html

   * Gerardo recommends: looking at Bryan Garaventa's work: http://whatsock.com/

   * Others designs we should consider?

7 MathML

    * EPUB 3.1 recommendation for MathML http://www.idpf.org/epub/a11y/techniques/techniques.html#sec-desc-002

    * Speech Rule Engine for MathML (Volker’s work continued from the math Sprint at CSUN.)

8 Other topics

## Discussion

Minutes Approved:Bruce Walker

### Topic: Web Speech API
Alan: Major browsers are starting to include the new Web Speech API

Gerardo: mentioned that Firefox is including this.
Gerardo: Mentions a Google Summer of code Project:  It was not our project, but I lobbied Eitan Isaacson to add it to their project list. 

Gerardo: (added some URLs after meeting)
* https://wiki.mozilla.org/Community:SummerOfCode14#Accessibility
* http://yesitsyash.blogspot.in/search/label/google%20summer%20of%20code

Charles: I found these relevant URL after the meeting which show not only Speech Syntheses but Speech Recognition APIs as well:
* https://hacks.mozilla.org/2016/01/firefox-and-the-web-speech-api/
* https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API
* http://www.eweek.com/cloud/google-chrome-browser-gets-speech-recognition-that-works-well
* https://blogs.windows.com/msedgedev/2016/06/01/introducing-speech-synthesis-api/

Sina:  TTS in browser is coming 2 years. Edge now has this and has little ways to go.  Ability to map to different voices on the system. HTML5 interfaces - best practices exploration, web developers, make website talk.  giving dev. access to live regions.

Mark: experimenting with web speech api - read aloud sync text highlighting.  SSML support windows edge support .  Mac platform is not supporting SSML via web speech.

Sina: async communication drag&Drop groups split off to investigate maybe a subgroup do we have a few folks 
there are more drag and drop (keyboard / screen reader focused, how to do with touch devices)  2 different aspects.
wigitization or web components across other devices. linearizing this process.  removing the process all together. Put&Place opportunity to make it more natively. Why does this matter.  traditional drag n drop could have events happen during the process.  could not take advantage of those interactions.

Who are interested (quick iterations, between now and next call to create a subgroup.  demo code if possible.)

Volker asking for participants
Volker: mathjax context menu, not sure how much time… available.

Sina: it doesn’t have to be before next call.  ongoing thing, just have a meeting just to.  happy to lurk on this group as well.  I not sure if I have time for code examples.

Mark: issue of dragndorop we have looked at for 2 months now match and associated.  and have a11y pearson, ETS, for accessible html someone from their task force sharing

Sina: is that you Mark or someone else?  they could manage that subgroup.

Mark: I will find someone to participate.  and should have someone to step up before next meeting in Nov. / Dec.

Sina: do you have a list of those strategies?

Mark: enable keyboard support / alternate interface for non-visual access. there are at least 4 or 5 approaches.
message for assessment group.  we can’t have interface affect the assessment.  we have to get the students to match items etc..

Sina: your major goal is that target area. that is primary goal of drag & drop. example exploration, pick up item from simulation to interact with other items before it drops.

Mark: we are looking at simulation environments.  Standard match and associated.  dove tales in IMS area.

ACTION: Creation of new D&D subgroup (Drag & Drop),  Mark to find a person to lead this sub-group, Charles to coordinate and schedule a meeting once we have all interested players which currently are: Sina, Volker, Charles, and a yet to be named developer from Mark's team.

### Topic: IDPF's EPUB's Accessibility Technique for MathML

Charles: I sent out a link to the idpf 3.1 recommendation on how their recommending mathML be encoded in publications and on the web. And that I basicly to use the fall back mechanisms within mathML to have the alt image as a png or svg and then there is the alt text within the mathML. But if a browser or reading system doesn’t get to the point, the whole thing will be surrounded by a div with an aria label that will have the text for the mathML. 

Sina: wouldn’t the div supersede the object in front of it? 

Charles: according to the example they have the div then aria label and then within that the mathML. So potentially if your reading system understands both it might read it twice. 

Sina: I’ll be very honest, I am not a fan of this approach.

Charles: but if that the reading system can’t do MathMl then you have nothing.
Sina: my understanding was that in that situation, because the MathML is an object would something like NVDA not drill down and do a contoniuous read on that. The speech authored by the screen reader is probably the speech what the screen reader user wants to hear and that would be replaced by the aria-label which is probably not nearly as good, and they wouldn’t know that there was an explorable math object there.

Volker: where we put an aria-label outside of the mathjax you can’t reach the rendered math inside. So I know that’s not mathML, but I can only assume it would be the same. 

Sina: I’m a little conflicted, this is the opposite of graceful fall back. Grace full tell you that you should have the information that is ignorable be the responsible by the more advanced technology. You should wrap it in noscript or something more prelevant. From a general streategy that would be the approach I would take. Otherwise let the MathML trump everything else. 

Charles: I can bring it up in the accessibility meeting tomorrow, but would need someone like yourself Sina or Volker to attend as well since you have more of a grasp than we do. The meeting is 8am tomorrow morning pacific time which is 15:00 UTC. 

Sina: I technically have an open slot, but I have a lunch meeting, so if we could front load that part of the conversation I could click on and jump off early.

Charles: I’ll talk to Avneesh who is running this with me and see what we can do. 

ACTION: Charles to reach out to the IDPF's Accessibility TF and Peter Krautzberger to arrange a meeting to discuss what the IDPF can recommend in our Accessibility EPUB Techniques document.

Sina: Is there any other comments on the MathML front before we move on to other topics?

Charles: there was one more thing we added at the last minute which is Volkers work coming out of the Math sprint at CSUN. 

Volker: do you want to mention anything or share with this group?

Volker: It appears like I might get some Mozilla funding to do more speech engine work. Otherwise, most of you are probablyh aware we’ve published the mathjax extension, the accessibility extention shich includes the speech real extention. And we are about to release the 2.0 extension.

### New Topics

Sina: for new topics I don’t have anything specific, but I think we might want to explore the possibility of one other group being formed based on what we thought was interesting from our first call given the gap between now and our next call. I wish I had the list of topics Charles organized from the first call. 
We could review the minutes if people want to bring that up for a second. But that would be my one suggestions, to get together a sub group to explore other topics.

### Emotion Detection

Charles: one thing that was a hot topic was the emotion detection. Even though I love this idea and that was one of the people who was going to be a new participant in this group, but he’s not here, and I’m trying to figure out how this would help in the education space, to make education materials more accessible. I see it as a potential need, but am having a hard time figuring out how it could fit into education.

Sina: I think you would have to take it pretty broad and think about the special interactions in the classroom. As a result of direct pedagogical material it may not be as high as a priority. 

Kyle: By emotion detection are we talking about video detection in real-time capturing of people’s face?

Sina: that’s right.

Kyle: It could be used in an adaptive learning environment. With special needs children you’re often trying to regulate emotion and make sure it’s not a negative experience while they are learning.

Mark: there are researchers here evolved in facial recognition work looking at engagement and looking at it for adaptive testing purposes.

Kyle: what was the branch of research we were hoping to build? Like a proof of concept or more mainstream?

Charles: more proof of concept so we don’t have to get it into something more specific, though if we could that would be great.

Sina: my concern is the surrounding infrastructure needed to prototype or evaluate any work in that space.

Kyle: I think prototyping could be done if someone knows web. There are wrappers in JavaScript where you can send and image and it will do all the coding and send back all the emotions for it, like this person could be 20% happy 15% sad, etc. so you can use the n umbers immediately and have the interface do whatever you want, I had a student using it like a captcha, “show a happy face and you can proceed”. I think their website is indico.io.
Sina: I was wondering if this was part of the Microsoft Cognitive Services. Sounds like it would be right of their ally. So are we thinking as a group that this is something we are wanting to look into? My inclination would be that unless we have someone passionate it about it and can help lead the effort we might want to keep it a reserve as a topic to fall back on.

Charles: I would love for Saqib from Microsoft to lead this, but I think his time just isn’t that there. 

Charles: (After meeting some related links)
* https://indico.io 
* https://www.microsoft.com/cognitive-services/en-us/emotion-api

Sue-Ann: this may be a good idea to resurface in the new year, because we will be reconnecting with Microsoft in the beginning of the year. 

Charles: okay, we’ll shelve this for now, but we will bring it up again, and reach out to Saqib and see if we can do something in the beginning of next year. 

Sina: any other topics folks are interested in, or interested in participating as a group to go off and work on? In the last call haptics came up and 3d printing came up. I think somewhat interesting is the idea that materials need to start being customized and personalized to the individual learner, while still maintaining the material, as well as assessments. I think this is a problem that will touch anything we don and talk about. Are there any thoughts on keeping things customizable while maintaining the integrity of the object?

Mark: anything we are focused on we want to see appearing in learning materials before the assessment.  Jason white is leading our work in that area.

Sina: what about on the Benetech side? 
Charles: not that I know of. We don’t have anything right now that we are actively prototyping or working on.

Sue-Ann: we had spoken to the U of Colorado and they and come up with some web based templates and started a project where you could generate customized STL files form that. For example if you had a pie chart you could enter in different values of that pie and customize it, but we hit a lot of bumps with the design process. But it was an interesting idea and is still very preliminary.

Sina: I could see work being done about generating parametrized models. 

Charles: is there anything we want to bring up to the TASC working group or the general advisory group?

Kyle: do we have a list of the sub groups we are interested in creating? 

Charles: we’re open for suggestions on what those groups would be. 

Kyle: do we know from the grant about the deliverables?

Anh: from a deliverables standpoint, this group isn’t technically responsible for those deliverables, so I appreciate the question, but I wouldn’t be too concerned. But what will happen is we will have some more ad-hoc groups emerge over time. I was recently talking to someone about sliders and I think that is something that will come up again later. But I think preceded with one group now as an alpha test is a good thing. I’m conscious about overburdening this group because I know it’s comprised of a lot of very busy people. 

Gerardo: Is there anyone looking at accessibility in the virtual reality context.

Sina: there are some companies looking at that. But as far as academic researchers there was some work done on second life which isn’t VR in the definitional stuff of the word. I’m not coming up with anything else too much off the top of my head.

Kyle: I have students working on an interactive display that is working toward VR, but I’m pushing them to think about accessibility. There’s a lot of unofficial thought on accessibility, but not a lot of public research as far as I know.

Sina: yes, most of the work that is coming to mind is cooperate or under NDA so I can’t talk about it. There may be an up tic with the shipment for HoloLens as well as the growing interest in AR which is tangent related to BR in terms of things like Pokémon go etc. 

Charles: (After meeting) found a relevant URL
* https://www.microsoft.com/microsoft-hololens/en-us

### Next Meeting
Our next meeting will be in either November or December







