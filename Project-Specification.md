Following describes the key features of our robot. Please feel free to leave comments to discuss this specification. When agreed, I will update it reflecting your comments. When this document will grow too long we will separate it into parts.

# MISSION

The mission of this project is to design a robot that allows students of different age to acquire knowledge of various ICT problems and academics to perform experiments in their fields. 

_Children and teens_ will be able to gain problem solving skills using algorithmics and simple programming interfaces. They will also learn about mechanics and physics interacting with physical objects in the constrained space.

_Older children up to adults_ will learn programming languages such as Java, Python, C or C# solving more advanced scenarios using game-based approaches.

_University, or doctorate students_ will use this robot to solve advanced robotics tasks requiring knowledge of computer vision and artificial intelligence. Extendibility of robot will allow to solve various tasks and challenges.

_Academics_ will be able to perform experiments in various contexts of robotics (e.g. social robotics, human-robot-interaction).

# WHY DO WE NEED A NEW ROBOT?

There already are many great robotic solutions (e.g. Nao, mBot, Bee-Bot, Lego Blocks), so why do we need yet another robot and why will it be successful? There are several reasons (see different robots in the Hardware section below):

Existing robots are not scalable through educational sectors and mostly target primary school kids with using meta-programming languages and simple interfaces or they are too big and expensive (Nao, Baxter) and fragile.
They use proprietary and expensive replacement parts (limited possibility for 3D printing)
There is no guideline (curriculum) on what to do with these robots (apart from bee-bot, yet also the provided book is very simple)

Current commercial cheap and simple robots have no use for academia or science experiments (e.g. social robotics)
... can you come up with more?

What we need is a perfect mix of solutions for all these drawbacks.

# COMPONENTS

We need to design following three components of our solution

## 1) Hardware

Body of the robot. Body needs to be sturdy, able to withstand a lot of damage when operated by students. Most of the non-electronic parts of the robot need to easily replaceable and 3D printable for lowering the cost of institutions and ability of creation of custom solutions. We need to develop / adopt a standard for attaching components to the body of the robot.

For inspiration on what the robot parts can have go to: https://www.robotgear.com.au or https://www.robotshop.com

Following is a list of available robot solutions (Further analysis of individual solutions is needed, mostly investigate pros and cons):

* mBot: http://store.makeblock.com/product/mbot-robot-kit
* Edison: https://meetedison.com/meet-edison-v2-0/
* Nao: https://www.ald.softbankrobotics.com/en/robots/nao
* Other humanoids: https://www.smashingrobotics.com/thirteen-advanced-humanoid-robots-for-sale-today/
* Really AWESOME solution from Bee-Bot (https://www.bee-bot.us/bee-bot.html)
    * Bee-Bot - REALLY AWESOME
    * HAS CURRICULUM
    * HAS NAVIGATION CARDS
    * Has a Ladybug cover for Clara ;)
* Constructa-Bot (http://www.science-sparks.com/2016/02/07/more-coding-for-kids/)
    * Blue-Bot
    * Pro-Bot
* Lego-Boost: https://www.tomsguide.com/us/lego-boost,review-4538.html
* UBTech Jimu BuilderBots Kit: https://www.tomsguide.com/us/ubtech-jimu-robot-kits,review-4928.html
* OTHERS: https://www.tomsguide.com/us/pictures-story/1021-best-robot-kits.html#s15
* Following available at: http://www.edtechs.com.au/Robots_and_Robotics_s/1521.htm?gclid=Cj0KCQiA1afSBRD2ARIsAEvBsNmkTUtAeRXK8runmFEn8H0-nGmBqjLk4BtvcNK8qKVEpgWKE_4oQWIaAqPyEALw_wcB
    * OzoBot Bit
    * OzoBot Evo
    * Parrot Minidrone
    * Tami Block
* Following available at: http://www.popularmechanics.com/technology/robots/g20/robots-christmas-presents-holiday-gift-guide
    * Parrot Minidrones Jumping Sumo
    * Parrot Minidrone Mabo Fly
    * WowWee MiP
    * Modular Robotics Exofabulatronixx 5200 - CHECK OUT THE CONNECTION SYSTEM !!!

## 2) Software

Interface to program, command and maintain the robot. This is further discussed in the robot features, but robot should be command-able on three different levels:

- a web interface allowing to write robot programs using different levels of abstraction (scratch-like / language) and programming languages (Java / Python / C).

- a software interface running inside the robot for programming autonomous and low level robot features 

- an external commanding system using e.g. gestures or (hand-drawn) markers read by the robot (similar to bee-bot). Imagine drawing a complete program on your desk using specific symbols and then observing robot performing it routines reading your symbols (or other external elements).
 
## 3) Curriculum

Most of the current robotic solutions from links from the Hardware section focus on delivering hardware, leaving use up to his / her imagination on what to do with it, most often failing to entertain already after several hours of use. We need to think how to deliver a primary / high school / university curriculums for using this robot in teaching some of the following:
* problem solving and algorithmic for kids
* programming for teens
* programming for adults
* computer vision
* artificial intelligence and machine learning
* robotics
* construction 
* physics
* ...

# FEATURES

Following is a list of key feature of our robot.

### 1. Operation Space

Robot needs to operate on a constrained space (e.g. desk), able to protect itself from harm.  
QUESTION: We need to be able to delimit the operation space somehow (HOW?). 
Ideas:
When robot detects a drop (end of desk) it will stop
Line with a marker of a specfic colour 
Some electronic part editing a line signal? (Which?)

### 2. Motion

The best possible solution is using 2 + 2 wheels as in most existing solutions. 
Robot needs to be able to turn 360 degrees while not changing location to be able to perform grid-like position changes.

We can also explore:
2 wheel solutions (Segway like)
Replacable motion actuators, creating a general API for motion and designing various motion actuators, e.g. bi-peds, quadrupeds, snakes ...

### 3. Autonomy

Robot should be able to operate in two modes:

Autonomous - robot's program is stored in robot's software it is read from the environment (e.g. gestures, cards).
Controlled - often, robot will need to be able to make very complex decisions (e.g. robotics or computer vision problems)

### 4. Sociability

In a specific configuration, robot should be able to display emotions and communicate with user using a voice interface. 

We can either use a specific hardware as in JIBO: https://www.jibo.com/
Or, we ca use a display as in AIDO: https://www.indiegogo.com/projects/aido-next-gen-home-robot--2#/

### 5. Commanding

Please see the Software part of this specification. Commanding need to be possible on three levels:

Inside the robot with external debugging possibilities
From external (web) interface 
Using external elements (gestures, cards, drawings)

### 6. Extendibility

Robot can be built into many different configurations using cheap 3D printable parts and various sensors (e.g. cameras, sonars) and actuators (e.g. arms, wheels, elector-magnets).

### 7. Sturdiness

Robot needs to survive careless handling by students of all ages. Broken parts need to be easily replaceable and plug-and-play.

### 8. Long Running

Robot should be able to run for hours without needing to recharge, or recharge (replace) process should be simple and straightforward. 

To explore:
* Wireless charging
* Easy transfer of "knowledge / commands" from robot to robot, so that discharged robot can be replaced by the charged one and immediately continue.
* Cable operation ? ... preferably not.