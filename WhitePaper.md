#MoneyForStudy
A User Powered Educational Platform  

**Author:** [nopara73](https://github.com/nopara73)  
**Email:** adam.ficsor73@gmail.com  

**ABSTRACT.** An educational platform where users either have to **pay or contribute to access new materials** enables participation to everyone, regardless of financial background.  
When a user choose to pay for a material that is created by an other user, **the creator gets payed**. As a consequence not only beginners, but experts are incentivized to join the platform and create more material in the hope of financial compensation.  
Users are not directly **paying for** specific materials, but rather for **a group of materials those are presenting the same topic**. The user then can choose which material it liked the most, so which creator should get its money. This competition guarantees an always growing quality of materials.  
In contrast to other educational solutions, **MoneyForStudy is based on content creation by its users**, here students are not isolated islands.  

##Introduction

When someone decides to learn a new skill, like a new programming language, she/he will encounter some obstacles.  

The method it chooses:

1. might be **expensive**,
2. **not likely to provide any experience**,
3. might **not be effective**,
4. **is likely not engaging enough**.

A user powered educational platform with the pay or contribute incentive structure solves the first two problem, applying the relevant psychology behind the learning and video game addiction solves the remaining ones:

1. With the pay or contribute incentive structure participation will be just as expensive as the user can afford it to be. Better, the user can profit right away by teaching others.  
2. By contributing the user gains experience. As it progresses further it will be able to act more freely. At later stages it would be even possible to incentivize them to contribute to real projects, to team up, start new projects, hiring lower level users for easy, robotic tasks or higher level users for more difficult tasks, start making money with the new skills they are learning and get rewarded in the platform for it.
3. The platform also incorporates the teaching of various techniques those teach the users how to learn and think, like S.M.A.R.T. goals, oblique strategies, SQ3R, mindmaps and so on.
4. The psychology behind addiction, especially the techniques video games are using to engage their players is a powerful toolbox for keeping motivation up.

The question of exactly what learning and motivational strategies to introduce is an open question and requires more study on the subjects. They can be incrementally implemented after the **Minimal Viable Product (MVP)** is delivered.

##Background

### [Dreyfus model of skill acquisition](https://en.wikipedia.org/wiki/Dreyfus_model_of_skill_acquisition)

![](https://github.com/nopara73/MoneyForStudy/blob/master/Wiki/Resources/NoviceExpert.jpg)  

According to the Dreyfus brothers a novice learns and behaves differently from an expert. (Surprise!) They identify five stages of skill acquisition: **Novice, Advanced Beginner, Competent, Proficient and Expert**.  
Novices need recipes, experts work from intuition. Novices do not consider the context, experts do. And everything in between.  
While there are a lot to talk about this, the takeaway is: depending on what level you are you need different ways to study. These stages are mirrored in MoneyForStudy. In the MVP we aim to implement only the Novice stage. Scaling to higher stages can be achieved later.

###[Multisensory input](https://en.wikipedia.org/wiki/Multisensory_integration)
![](https://github.com/nopara73/MoneyForStudy/blob/master/Wiki/Resources/MultiSensoryInput.jpg)  

We do know if a material is presented to us in different ways not only our understanding on it will be better, but also it will retain better. Users are expected to come up more novel and unique ways to present a topic to their peers in order to stand out and win the competition. This is how the multisensory experience materializes itself in MoneyForStudy.

###Learn by synthesis as well as by analysis
![](https://github.com/nopara73/MoneyForStudy/blob/master/Wiki/Resources/SynthesisAnalyis.jpg)  

|Excerpt from [Andy Hunt's Pragmatic Thinking and Learning](https://pragprog.com/book/ahptl/pragmatic-thinking-and-learning)|
---
|And you might already be reaching for synthetic learning more often than you think. When faced with a difficult design problem, or an elusive bug, good programmers generally have an urge to reach for code and build something that they can learn from. That’s R-mode synthesis, as opposed to the L-mode analysis. That’s why we like prototypes and independent unit tests. These give us the opportunity to learn by synthesis—by building.|
|In fact, synthesis is such a powerful learning technique that Nicholas Negroponte of the MIT Media Lab suggested in Don’t Dissect the Frog, Build It [Neg94] that to really learn about a frog, traditional dissection is not the way to go. The better way to learn about a frog is to build one.|
|That is, task the students with building a being that has froglike characteristics. It’s a great way to really learn what makes a frog a frog and how frogs are adapted to their particular environment. It’s a perfect example of learning by synthesis.|

Gaining experience is learning by synthesis. MoneyForStudy encourages students to gain experience, on lower Dreyfus stages by teaching and interacting with peers, on higher ones by encouraging participation in real world projects. Knowing how it will be achieved on higher stages is not essential for the MVP.

###[Bitcoin](https://www.youtube.com/watch?v=BXFeTp_k13U)
![](https://github.com/nopara73/MoneyForStudy/blob/master/Wiki/Resources/Bitcoin.jpg)

Bitcoin is a digital currency and a payment network that is expected to revolutionize the world economy. It is the currency of the Internet and the most advanced and global form of money we know today, accessible for anyone in the world.  
In contrast, using traditional payment systems would automatically lock out the vast majority of human population from participation. The regulations they have to impose on their customers would invite legal and technical problems and the MoneyForStudy platform would inevitably be stifled into regulatory lethargy, just like many others in the sharing economy. The development of our platform should not suffer from bureaucratic overhead. (Looking at you Uber!)

##Design

###Topics
The platform would consists of topics. Every topics has a guru that put the new students into their path, by creating the first lessons, those are free. As the students progress, the complexity of the game grows and the contribution of the guru will weaken. Also some introduction of some instructors, those play a moderator roles might make sense.

###Levels (Dreyfus model)
I became familiar with the Dreyfus model through the book, called Pragmatic Thinking and Learning. Regarding levels I did not come up with a clear terminology yet, so don't get hanged up. The main levels are the stages of Dreyfus model: Beginner, Advanced Beginner, Competent, Proficient, Expert. Dreyfus recognizes different characteristics how people learn and behave on different stages. For example beginners need strict recipes, while at later stages more flexibility is needed.  
The implementation of the system starts with the Beginner stage and later it will scale to higher stages.

###Multisensory input, learning by synthesis
If a material is presented in many different ways, understanding of it will be better and more efficient.  
Also learning is more efficient by first doing it and later understanding it.  

####Mainstream
The Mainstream of the beginner level is always free. There are tasks, similar to [hackthissite](https://www.hackthissite.org). First the student tries to achieve the task by itself (learning by synthesis). If the student fails it can access the associated materials in the Sidestream to get more knowledge on the topic.
####Sidestream
But this section is not free. The student has to pay for it with in-game credits. It can acquire in-game credits by paying or by contributing. Contribution can take many different forms, the only limit is imagination and the complexity of implementation.  
The most basic contribution is creating a lesson, the lesson will get into the sidestream so when a user unlocks a sidestream topics it will see the lesson created. If the user payed, it can decide which lesson is the best and so the (real) money will go to the creator. This incentivizes students to create creative, interesting material, like videos, different exercises, teching websites and so on (multisensory input), so they win the competition, get better feedback and more paying user choose to try their lesson, therefore more likely to get the money.  

##Early adopters  
First only one topic opens on only the Beginner level.  
I recognized the need for technical people in the Bitcoin community, they want to learn programming, beacause of Bitcoin. I am co-authoring the [Bitcoin C# book](https://programmingblockchain.gitbooks.io/programmingblockchain/content/) so SudyForMoney is in a great position to open with the topic of a Bitcoin themed C# programming. It can scale to many other topics and other Dreyfus levels later, after it estabilished itself.  

##Conclusion
MoneyForStudy has the potential to take a beginner to the level of an expert and get their career on its way on with the connections they will have to build during the process of studying.  
  
##References
[Andy Hunt - Pragmatic Thinking and Learning](https://pragprog.com/book/ahptl/pragmatic-thinking-and-learning)