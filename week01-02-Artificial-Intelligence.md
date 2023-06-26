# How can we prototype something unknown yet?

In this lecture, we will think about how to shape future user experience. It is not an easy question because we need to deal with the experience of what hasn't realized yet. But, it is not possible to do so as we learned how the stories for the future can change the society. We will touch a bit of the future storytelling -- especially with science and technology. Then, we will cover our first topic - artificial intelligence. 

## Agenda:
1. Learning from the stories about the future 
2. artificial intelligence and artificial life - history and current landscape
3. virtual assistants -- inner workings
4. prototyping: human in the loop + wizard of Oz 
5. what can be automated vs. augmented?
6. demo: chatbot, mobile keyboard interaction

---

## 1. Learning from the stories about the future 

I would like to start with these paintings from Victorian era. 

[https://www.christopherroosen.com/blog/2019/9/17/victorian-visions-of-the-future-say-a-lot-about-the-power-of-our-assumptions]

https://publicdomainreview.org/collection/a-19th-century-vision-of-the-year-2000

https://paleofuture.com/blog/2013/4/26/nobody-walks-in-la-the-rise-of-cars-and-the-monorails-that-never-were

https://www.theatlantic.com/science/archive/2017/10/imagining-the-future-is-just-another-form-of-memory/542832/

https://singularityhub.com/2012/10/15/19th-century-french-artists-predicted-the-world-of-the-future-in-this-series-of-postcards/


Here are some old pictures and drawings about the future -- from about 100 years ago. You can see some are similar to today's object or some are still for the future. But, i want you to think further -- when those artists visualized the story - the images are just from their imagination. What we want to do is quite similar to what the artists/ illustrator for the scientific fiction did. We want to provide a vivid picture how who will use which technology. Among many possible technology, we will start with AI - artificial intelligence.

## 2. artificial intelligence and artificial life - history and current landscape

To understand 'what' artificial intelligence - We need to have a closer look in history because their definition and meaning has been changing.

### 1) History of artificial life, automata, robots

In history, the question about life -- 

* the artificial creatures found in the Greek, Mayan, Chinese, and Jewish mythologies, where human beings acquire the divine ability to make living creatures through magic.

* why may we not say that all automata (engines that move themselves by springs and wheels as doth a watch) have an artificial life? (Hobbes, Leviathan -- https://www.gutenberg.org/files/3207/3207-h/3207-h.htm)

* Descartes also considered the living as being mechanical: life being similar to a clockwork [Descartes, 1677]

https://www.frontiersin.org/files/Articles/109475/frobt-01-00008-HTML/image_m/frobt-01-00008-g001.jpg

* In 1951 that the first formal artificial life (ALife) model was created, when [von Neumann (1951)] was trying to understand the fundamental properties of living systems.

* cellular automata continued in the 1970s and 1980s, the best known examples being Conway’s Game of Life

* cybernetics studied control and communication in systems ([Wiener, 1948]; [Gershenson et al., 2014]). Cybernetics and systems research described phenomena in terms of their function rather than their substrate, so similar principles were applied to animals and machines alike.

* homeostasis ([Ashby, 1947a], [1960], [Williams, 2006]) 
* autopoiesis ([Varela et al., 1974], [Maturana and Varela, 1980])

###### Excerpt from https://www.frontiersin.org/articles/10.3389/frobt.2014.00008/full

--

### 2) Robot, automaton, mechanical turk

around 3000 B.C.:  Egyptian water clocks used human figurines to strike the hour bells.  In 400 B.C., Archytus of Taremtum, inventor of the pulley and the screw, also invented a wooden pigeon that could fly.  Hydraulically-operated statues that could speak, gesture, and prophecy were commonly constructed in Hellenic Egypt during the second century B.C.

In the first century A.D., Petronius Arbiter made a doll that could move like a human being.  

Giovanni Torriani created a wooden robot that could fetch the Emperor's daily bread from the store in 1557.  

Robotic inventions reached a relative peak (before the 20th century) in the 1700s; countless ingenius, yet impractical, automata (i.e. robots) were created during this time period.  https://en.wikipedia.org/wiki/Automaton

The 19th century was also filled with new robotic creations, such as a talking doll by Edison and a steam-powered robot by Canadians. 

###### Excerpt from https://cs.stanford.edu/people/eroberts/courses/soco/projects/1998-99/robotics/history.html


--

### 3) artificial intelligence and machine learning

How do we tell if somebody (or something) is intelligent?

There are many types of intelligence (Gardner's theory of multiple intelligence)

Turing test - imitation game

Chinese room experiment 

>> Critical Thinking: Is it all about interface/ interaction after all? 

Variations of Turing test:

https://en.wikipedia.org/wiki/Loebner_Prize

https://en.wikipedia.org/wiki/Kuki_AI

#### Eliza

**Try Eliza:**

https://www.masswerk.at/elizabot/

https://web.njit.edu/~ronkowit/eliza.html


**About Eliza:**

https://www.chatbots.org/chatbot/eliza/

Pygmalion by George Bernard Shaw -- https://www.gutenberg.org/files/3825/3825-h/3825-h.htm

If you are more familiar with this: My Fair Lady -- https://www.youtube.com/watch?v=Cl1yZHF8Yq8

**Recent media:**

Young Sheldon, 1x12 All Sneak Peeks "A Computer, a Plastic Pony, and a Case of Beer" https://youtu.be/2V9skeVray4

https://youtu.be/hJd056a9OlM?t=137



### 4) virtual assistant, conversational agent

Brief background history conversational agent (from Hey Cyba, Ch1.2)

A Speaking machine by von Kempelen (1791), who was famous for his chess-playing mechanical turk (which turned out to be a hoax), used pipes to human speech like sound. https://artsandculture.google.com/story/the-%E2%80%9Ckempelen%E2%80%9D-speaking-machine-leibniz-association/2QUB7hLe64FKJA?hl=en

Dudley' VODER (1932) to mimic human speech production by injecting buzzes and hisses into a bank of bandpass filters by operating keyboard and foot pedals (like organ). 

Rule-based system - the Hearsay II system in speech recognition (US DARPA)

Speech synthesis from text using a rule-based system. MITalk (the basis for the synthesizer used by Stephen Hawking)

The researchers found it difficult to emulate human speech recognition, so rather than write rules, they designed models that describes the observed statistical properties of speech (hidden Markov models, HMMs). With the training process, the probability of the of any unknown speech can be calculated. 

Around the mid 1990, with the combination of rule-based and statistical techniques, researchers could provide basic sentence analysis and natural language generation. IBM built a system called Watson which can answer general knowledge questions posed in natural language. In 2011, Watson competed in the US TV show Jeopardy and won first prize. 

With Cognitive Assistant that Learns and Organises (CALO) project (invented by Adam Cheyer), researchers produced a set of useful technologies for natural  processing and personal task automation -- and later integrated to form Siri. (which was purchased by Apple and launched via iPhone in 2011)

In 2014, Amazon personal assistant Alexa, Amazon invented a loudspeaker Echo with multiple microphones. Microsoft launched Cortana. Google launched Google Assistant in 2016 that can answer for the general knowledge from internet. 

However, the chatbots are a more specified group for social interaction, such as front-line customer support. The interaction is more of relationship building, or Social bots.

Such as XiaoIce (Microsoft) 

https://direct.mit.edu/coli/article/46/1/53/93380/The-Design-and-Implementation-of-XiaoIce-an

https://news.microsoft.com/apac/features/much-more-than-a-chatbot-chinas-xiaoice-mixes-ai-with-emotions-and-wins-over-millions-of-fans/


Hello Barbie:

https://www.wired.com/2017/02/hello-barbie-hologram-matell/

https://d3.harvard.edu/platform-digit/submission/hello-barbie-ai-making-childrens-dreams-come-true/

Lucas Ives from Pullstring on chatbots https://youtu.be/6GFBy2UfhpI?t=215


## 3. virtual assistants -- inner workings


--

Then, GPT (Chat GPT by open AI)?

https://openai.com/blog/chatgpt

Machine learning - deep learning, supervised learning, we may spend some time to review what it means by 'training'

GPT, Generative Pre-Training

https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web





## 4. prototyping: human in the loop + wizard of Oz 

Hayles (1999). How we became posthuman. http://web.stanford.edu/class/history34q/readings/Hayles/ALife.html

https://www.nngroup.com/articles/wizard-of-oz/

Discussion: what can be automated vs. augmented?



## 6. prototyping demo: chatbot, mobile keyboard interaction


readings:

- Hey Cyba (selected chapters)
- Hamlet on the Holodeck: The Future of Narrative in Cyberspace 

https://www.christopherroosen.com/blog/2019/9/17/victorian-visions-of-the-future-say-a-lot-about-the-power-of-our-assumptions

https://casbs.stanford.edu/programs/projects/imagining-adaptive-societies


---

activities & assignment
- rule based chatbot 
- (optional) keyboard input, origami | protopie
- A01: Conversation design

---

