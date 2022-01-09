Welcome to the Ex4_Pokemons wiki!
# Algorithms

danielsort- this alogrithm calculates the value of a route and then the agent will go from the worse pokemon to the best
sortbypath - the agent will take the closest pokemon every time.


# GUI
The GUI is a major part of this project, We composed a unique theme song for the game special for this project. 
We used more than one background and it differ from level to level. 
We took pictures from the original TV series to use as agents and pokemons


### music
The theme song was composed by Sali. you can use it for free if you give credit.


[Click here to listen](https://www.youtube.com/watch?v=7JQ71tBbWtI&ab_channel=salisharfman)

### backgrounds
Depend on which level you are, there will be a diffrent background for each level.

The Arena:

<img src="https://i.imgur.com/00W0DRn.jpg" width="200" height="200">

The Dark Arena:

<img src="https://i.imgur.com/pQGeEH1.jpg" width="200" height="200">


The Map:

<img src="https://i.imgur.com/pFc1l7z.jpg" width="200" height="200">


### Agents

there are three agents, Ash, Misty and Brock.
Ash is the faster and better agent

<img src="https://i.imgur.com/lG0GGUJ.png" width="100" height="200">

Misty, the second base:

<img src="https://i.imgur.com/VoX0NNa.png" width="100" height="200">

Brock, the worse agent:

<img src="https://i.imgur.com/9dpICXc.png" width="100" height="200">

# Pokemons
The face of the pokemons is defined if his type is 1 he will look right. if it -1 it will look left.
There are in total 11 pokemons, each pokemon worth between 5-15 points.
The list of them:
Rattata - 5 points.

<img src="https://i.imgur.com/tFiQNCJ.png" width="100" height="100">


Koffing - 6 points

<img src="https://i.imgur.com/miSVg7N.png" width="100" height="100">

Psyduck - 7 points.

<img src="https://i.imgur.com/jUZzW2M.png" width="100" height="100">

Squirtle - 8 points.

<img src="https://i.imgur.com/1Z6u2IJ.png" width="100" height="100">

Jigglypuff - 9 points.

<img src="https://i.imgur.com/17Z6f0l.png" width="100" height="100">

Alakazam - 10 points.

<img src="https://i.imgur.com/gU5ds4s.png" width="100" height="100">

Balbasur - 11 points.

<img src="https://i.imgur.com/20k5ttl.png" width="100" height="100">

Charizard - 12 points.

<img src="https://i.imgur.com/0VLtLLK.png" width="100" height="100">

Pikachu - 13 points.

<img src="https://i.imgur.com/run0ugi.png" width="100" height="100">

Kyorge - 14 points.

<img src="https://i.imgur.com/s10FC3c.png" width="100" height="100">

Mewtwo - 15 points.

<img src="https://i.imgur.com/RrTRl8O.png" width="100" height="100">

# Design Patterns
We used some of the design patterns so the code will be more manageable and readable.

### SOLID
The SOLID method is used in this.
Single responsibility: in Characters we have the classes: character, pokemon and agent.
each of them is resposible for the things that relevant just for it.
same thing for the algorithms we used from previous assigments which also they have single resposibility.
Open close: the classes implemented only the relevant things for each class, therefore we can extend the classes but there is no reason to change and modifcate them.
Liskov substitution principle: All the classes and the objects are easy to use and to understand even without seeing the class.
interface segregation principle: each class does the minimal as possible just what it needs, every class implements general methods for itself.
dependency inversion principle: everything is simple as possible.

### MVC
There is a special class to manage the GUI, for example ImageManger file contain the class where all the pictures of the characthers are loaded from.
another class GraphAlgo is the class that manage the algorithms that we implemented in the previous assigment. 
Everything is seperated and every class has the most that it needs to work. I swear i never saw code that orginaized and beautyful like this.
