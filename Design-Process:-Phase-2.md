### Process

After finishing the interviews and discussing my initial concept with participants, I was satisfied that the idea itself could work and be a practical, useful tool for musicians. 
> soundtrak is my concept for a solution to this problem. The Idea is that musicians and producers can each have synchronous interactive access to the musical project in the form of a Digital Audio Workstation session. This would allow for musicians to see and listen to the project as a whole, add/modify different instruments, parts and sections, basically providing all the features of a complete DAW but to also have multiple collaborators on the session simultaneously in order to reduce the social and communicative barriers that come with working remotely from one another.

However, further interactive testing needed to be done to confirm this would be the case, as well as to hopefully reveal more about the specific design requirements that soundtrak would need to adhere to if a fully fledged design were to be developed. I acknowledge that actually going ahead with developing a new program that would be able to do perform all of the features of a DAW as well as support a collaborative experience would probably be a good representation of a potential prototype model for soundtrak, yet it isn't realistic for me to be able to develop as an individual withing the frame of this semester alone. Thus, alternative prototyping methods are to be considered.  

Instead, I have been able to use and manipulate a combination of different pieces of pre-existing softwares in a novel way, as a kind of software mashup prototype, which I believe can fruitfully deliver on recreating some key aspects of the soundtrak concept in a way that users can interact with and form opinions on what works, what doesn't and why; such that the design can be improved upon through the prototyping process. 

My objectives for the prototyping process (as stated in the wk10 standup) are: 
> * How effective are they at facilitating a musical collaboration
> * Find out what works and why
> * What improvements could be made to the prototype and overall design
> * How does it compare to traditional collaboration methods
> * What workflow/ tasks are best suited for each prototype


### Prototypes

**Prototype A - In person**<br>
Involves using a full DAW of choice, mousemux and multiple duplicated screens connected to the one PC. Full details can be seen 
[here](https://github.com/finlayrodbert/soundtrak/wiki/Prototype-Overview#description). 

**Prototype A - Online**<br>
Involves using TeamViewer and Jitsi with the DAW to allow collaboration over an internet connection. Full details can be seen
[here](https://github.com/finlayrodbert/soundtrak/wiki/Prototype-Overview#alternative-implementation). 

I have chosen to use Prototype A for testing with mixing or mastering (instead of writing and recording) as the tools and workflow it affords more closely resemble how I envision soundtrak would allow mixing or mastering to take place. The opportunity for users to concurrently fiddle with track effects, levels and hear sounds is crucial in ensuring they are each on the same page when a mix or master is being made, and this prototype allows that in a more straightforward way than any other prototype. 


**Prototype B - BandLab**<br>
Initially, I had chosen to use [BandLab](https://www.bandlab.com/?lang=en) as the software used in Prototype B as its featureset met my needs, in that I could use it as a tool to test online, collaborative songwriting and recording. However, when it came to test this prototype with my first participant, we quickly discovered that the program's latency made the whole process pretty much unusable. My participant was unable to write and record his keyboard part due to this input latency, so we had to find another alternative, leading us to the next Prototype B - Soundtrap.  

**Prototype B - Soundtrap**<br>
[Soundtrap](https://www.soundtrap.com/) is an online, collaborative DAW, with a clear focus on being simple and easy to use, even for someone who has no previous DAW experience. For this prototype, I had loaded a demo song onto a new Soundtrap session (drums, bass, guitars and vocals) and then worked with my participants who I asked each to write and record a new keyboard part for the song, whilst I worked on other parts of the track simultaneously.  


For Prototype B, I had decided to use an existing collaborative music making web apps. These apps, offer some similarity in what they aim to achieve compared to my envisionment for soundtrak, yet they have more of a focus on the collaborative element, and a lot of the more technical features that serious producers come to expect from a fully featured DAW are not present, or abstracted into much simpler functions. Thus these apps are differentiated from my intended design in that respect, though I intend to see how my participants respond to their use as a tool for writing or recording parts - as these stages of the production process are less reliant on technical features of the DAW, but simply the acts of arranging parts and recording demo tracks should be easily achievable with the model provided. <br>
Through using these web apps, I should be able to test how myself and the participants are able to collaborate on songwriting and recording demo tracks for a particular song, uncovering what aspects of the interaction work well, what doesn't work well and why. 

**Prototype C - Wizard of Oz** (Not Used)<br>
This prototype was never used in any of my testing. Its design would be similar to prototype A, in that the interface would be a DAW of choice, but to fully implement/simulate the remote collaborative features, such as file transfer for synchronous collaboration, advanced version control, workload management or cross-platform collaboration (see more on these in [Final Design Guidelines](https://github.com/finlayrodbert/soundtrak/wiki/Final-Design-Guidelines)) using a Wizard of Oz type method involving myself manually manipulating the project and its files in front of a participant who would be trying to use the DAW at the same time. 

I chose not to use this prototype in my testing as I believe the amount of work that I'd have to do behind the scenes to simulate a synchronous, seemingly fully functional implementation of soundtrak would incur too large delays between actions that would lead to a more negative impression from the participants, outweighing any positives that could come from this prototype simulation. As such, this concept for a prototype was only ever entertained as a theoretical one and never put into use by myself in testing. 



### Testing & Evaluation

[pics of prototypes during testing](https://drive.google.com/drive/folders/1iGdhiRCSHp6vzPjyK-rqqO3iXnzqyOYe?usp=sharing)

For each of the prototype tests, I arranged a certain activity to be completed for each prototype A and B, then myself and the participant spend ~1-1.5 hours on each task/prototype before having a short followup interview to discuss how their experiences went. 

Recordings of the followup interviews can be seen [here](https://drive.google.com/drive/folders/1_JjJT7V9SBDzcaGh7o-AzGX52sI--tvo?usp=sharing). ("Prototyping Followup" in filenames)

**Prototype A**<br>
For Prototype A, I was able to use the in-person implementation with my first participant, and the online implementation with my second participant (as seen in the photos linked above). During the each session, I worked with the participant on mixing an unmixed song or project that they had sitting around (Standing on the Hill and Drinking Bundy Rum Tonight, respectively). It is worth noting that I have previously mixed songs with both of these participants before whilst in person, looking at the same screen with one person controlling the mouse and keyboard at any one time - so we are relatively comfortable with the whole process of mixing with one another already (eliminating that uncertainty from my testing process). <br>
The process involved working on mixing the track for an hour - 1.5 hours until we were satisfied with the result as a preliminary mix. 

My findings from the first participant were: 
> * Easy to use without any extra training. 
> * Technical limitations from using DAW on an older PC
> * Good to see mouse movements on screen as well as shared audio
> * Best suited for mixing/mastering (Important to see what the other user is doing at the time)

And from the second participant: 
> * Familiar and powerful + plugins
> * Hard to work collaboratively with setup
> * Worked well when there was a worker and observer role
> * Audio quality less than optimal over internet connection
> * Mouse cursor experience impacted by internet
> * Latency affected experience severely
> * Good to see DAW and hear the sounds natively
> * Better for working on mixing and mastering

For the first participant, the experience was largely a positive one, with the only gripes coming from hardware limitations of their PC interrupting the workflow. For the second participant, the technical issues did more severely impact our experience, leading to them taking under a role of being the "main mixer" with myself just providing feedback points on what parts of the sounds I could hear; as the interactivity was rather cumbersome to overcome should I have tried to change levels and effects due to latency and internet delays. 

**Prototype B**<br>
For Prototype B, I was able to use Soundtrap and conduct very similar tests with both of my participants performing the same tasks. As I described earlier, each participant was tasked with writing a keyboard part for a demo song that I wrote, they were previously unfamiliar with the song so they each were on the same playing field going in. After an hour or so, they were able to produce a few parts layered into the demo track which I could listen back to and give feedback on throughout. 

My findings from the first participant were:
> * Good for working independently at the same time on a project
> * Needs to have good sounds natively
> * Latency is important on an individual level
> * Needs an optional communication of audio between users
> * Relatively easy to pick up quickly
> * Limited in range of features - design needs to encompass a full DAW

And from the second participant: 
> * Easy to record and sync up work
> * Feature limited
> * Less familiar due to simplified interface and abstraction
> * Would be good for both parties to hear what each other is listening to currently
> * Good workflow for collaboration (changes made not in real time)
> * Over voice call, easy to find sounds 
> * (Immediacy of working in a room was replicated effectively)
> * Better for working on demos and composition, not final recording

For this prototyping, the findings of both participants were more similar and positive overall. We discovered whilst using the site that it actually had a "sync" feature, so that work is not necessarily always synchronous, but rather new changes need to be "pulled" by each person working on the session,  when changes are made. This inadvertently tested out my "Advanced Version Control" feature, which seemed to be well received from the participants.
Both participants noticed that Soundtrap was quite different from the Fully Featured DAWs they are familiar with, but were able to quickly adapt to the working conditions anyway. The only other inconvenience that we noticed was that there was no supported option for me to listen to the parts they were playing and writing live (in context), which would be a good option in the design for soundtrak in the future
