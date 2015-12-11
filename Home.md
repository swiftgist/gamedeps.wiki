Welcome to the Gamedeps wiki!

#Intro
The goal of gamedeps is stated in the README, which is to give Linux gamers a helping hand in resolving dependencies.  Originally, I intended to use Shoes4 for the interface but I had not used Shoes in a couple of years.  Considering I only had a week, I decided to try Thor for a command line interface instead.  The colors work and the interface is simple.

Gamedeps does not make any changes to your system.  While buttons that magically fix things are often welcomed, those solutions involve constrained scopes requiring systems to operate identically with little variations.  For instance, do you install your games in /opt?  Or /usr/local/games?  Or somewhere else? The other issue with personal computers is the myriad of correct answers for hardware and software combinations.  There can be more than one right answer.  For example, a game may work fine with multiple versions of wine.

As a result, gamedeps expects the user to run the commands themselves and to learn a little about the different parts of their system.  A game might be the most demanding application that somebody will use.  Between the hardware acceleration for video, smooth audio, network connectivity and actual cpu, memory and disk use, other applications simply do not have that many dependencies.

The priority of gamedeps though is to get the game working quickly and to give the user the gratification of playing.  Finding this site and installing a utility is enough of a diversion.  

##What's missing?
One intended component is completely absent and that is the *tut* subcommand.  While some issues are resolved with one liners, others require more explanation.  To keep the interface simple, any warnings or missing dependencies respond with a corrective action.  The *tut*, short for tutorial, subcommand intends to mimic an adventure book.  The general idea is to offer a brief paragraph and then multiple choices leading to other tutorials.  

The other sundries are

*Create a spec file  
*Write a man page

##What's not intended?
Gamedeps does will not have general tutorials explaining the installation of proprietary drivers or using wine prefixes and how to recover when things go awry.  The topic is involved and there are likely better resources already.

The other topic is general command line knowledge.  While this is necessary, the scope of gamedeps will restrict itself to verifying dependencies and recommending actions.

