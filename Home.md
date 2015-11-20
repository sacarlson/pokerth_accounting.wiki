# Pokerth_accounting
By sacarlson
Updated Aug 29 2015

##Contact us
Contact us at: freenode IRC #stellar-dev  https://kiwiirc.com/client/irc.freenode.net/#stellar-dev or https://stellar-public.slack.com.  On IRC or slack.com please don't ask if you can ask a question JUST ASK IT.  Don't always expect an answer in real-time, we do sleep at times (bkk time).  I do monitor IRC/slack 24/7 and return most requests within 24 hours.  If you don't remain on-line on IRC to get your answer, you may see the response to your question here in the wiki after I've read it.  Much of this wiki is created by people asking me questions.  There is nothing we like more than hearing from people using the system even if your not having problems.

Donations accepted in Stellar XLM at:  GDW3CNKSP5AOTDQ2YCKNGC6L65CE4JDX3JS5BV427OB54HCF2J4PUEVG



## What is Pokerth_accounting?
pokerth_accounting.rb is a small add on ruby program that runs on the side of the popular Pokerth open source Texas holdem poker game.  It's original intent is to test the interface of real money gaming to pokerth using crypto currency such as Bitcoin Stellar XLM or Ripple crypto money but it can now also be used as a simple accounting method or score keeping method for pokerth that can supplement the present ranking system that is presently used to judge you opponents skills. 


## Present working features

*  Local accounting of each player you play with to see how much money or chips over time you have lost to each game player on pokerth.

*  Real time Stellar.org network currency transactions done at the end of each hand (can be disabled to only do local accounting above)

*  Changeable currency to any Stellar.org supported or created currency, default is worthless CHP chips on Stellar testnet, but also Bitcoin BTC or USD, EUR, YEN, GLD.... any crypto currency also can be transacted on live.stellar.org and on the Ripple network.

*  Settable issurer of currency gateway on Stellar or Ripple networks

*  Auto creation of a stellar.ddns.net account and a Stellar.org testnet account number and secrete number at first run that is auto credited with crypto starting cash chips of 100,000 CHP to start for FREE from http://stellar.ddns.net.  Note: you will need to run pokerth first and setup your http://www.poker-heros.com account in Internet Game first to setup your poker-heros nickname if you haven't done so already that we will need here.  

* Global score keeping of how many CHP you made or lost and to whom, that the whole world can see, for all registered [http://stellar.ddns.net](http://stellar.ddns.net) players.  At present it's just a simple table with the Stellar CHP and STR balances on test.stellar.org network of every registered player.  We will make it pretty with searches for players and stuff later. 

*  Settable Stellar or Ripple or other currency networks you create can be selected

*  Chip multiple selectable (Chip_Mult) to allow 10,000 chips to be just 1 cent or .0001 BTC or any multiple.

*  Audio voice status can be enabled to hear status of Stellar transactions going in and out in real time.

*  Audits transactions received on Stellar with what was seen locally in game play

*  by default we use the completely free Stellar.org testnet with worthless but trackable CHP

*  All transactions on Stellar.org are public and trackable so you can research who won how many chips from who at what time.   This is also good to research possible players that you think might be colluding

* In Real money mode you can play for real money in any country in the world in any currency without having your assess taken away.  This is due to the uncentralized payment system of Stellar.


* Disable Future Stellar payments to selected players in present and future games.

* Basic tools are also included in package to allow for sending currency or chips you already have to other players or trading chips or currency for other chips or currencies on the Stellar network.  These tools are not fully covered in this manul.  At this time you will have to look inside each of the ruby *.rb files to get a better idea what is contained in each and how they work.  If you have any questions feel free to ask me sacarlson at freenode IRC #pokerth and I'll add your questions and my answers  to this document for others to read.

* This package also contains files and setup to create a simple AccountServerURL including php programs and mysql database setup file and instructions.  This is optional not needed by most people but here as a reference for people that want to add to it and make improvements or if you want to setup your own private game network.  This is the system used presently to convert your poker-heros.com nick name into a Stellar account number so your friends know who they play with and were to send the funds.

* Now upgraded to support the new Stellar networks Stellar-core with interface through horizon or direct to a local running stellar-core or through the new mss-server websocket protocol.


## How to install and use
## Simplified Instructions for Debian type systems:
note: New debian package now available to make installs on Ubuntu, Mint, debian easy. just double click on pokerthacc-1.0-2.deb that is included in the download zip package or:
 ```
git clone https://github.com/sacarlson/pokerth_accounting.git or download zip file
cd ./pokerth_accounting
sudo apt-get update
sudo gdebi ./pokerthacc-X.X-X.deb
```
To start program from an xterm $ pokerthacc
will startup both pokerth and pokerth_accounting.
 There is a pdf file in the package that can also be seen here at: [https://github.com/sacarlson/pokerth_accounting/blob/master/instruction_manual.pdf](https://github.com/sacarlson/pokerth_accounting/blob/master/instruction_manual.pdf)  That provides details of how to install, how to use and a breaf outline of the present features included at this time. It also contains embeded screen shots and explains what is seen on the screens in the doc.  There is also a video showing an example install that can be seen here https://drive.google.com/file/d/0B4pSHwxHXW9SV3haQ0pZYTRqOUU/view?usp=sharing
This is an 8 minute video showing a complete from download to install of pokerth_accounting on a fresh installed Lubuntu system that was running in Virtualbox.  This install was done on commit 79ad337268.

## How does pokerth_accounting work? 
I had originally intended on releasing a modified version of pokerth that would have the needed added features to allow pokerth to work with real or fake worthless crypto money as the first real money peer to peer P2P poker program.  But I later found that to start, this might not be necessary.  I found after some research of the code, that pokerth has the option if enabled to create logs of each event in the game that are saved in sqlite database files.  I found it simple to just create another program process written in Ruby that simply pools the event logs of pokerth every 5 seconds.   What it looks for in this data from pokerth, is if I loose a hand, I find out who the winners are and setup a transaction to pay each of them my part of the pot that I put in the hand, all in real time.    At this point the transaction is sent on the Stellar network to make the needed deposits to the determined winning parties.  These transactions can also be set to a Stellar transactions of real or fake worthless assets to each winning opponent that was playing the game using Stellar transactions.   At present pokerth_accounting runs mostly in the background but also can be run in a terminal to view debugging information on the console.  The output at this time that includes transaction history and total payments of each player every played is recorded in an sqlite data base file that can be viewed with GUI tools to view and analize them.  In pokerth_accountings present state, you must not exit pokerth until after you have had at least one hand with no losses.  With early exit before poketh makes the next sqlite database update, pokerth_accounting will fail to send the last transaction of your funds to the last winners of the last hand.  I hope to find a better way to do this at some point, but this is how it is at present.   A more detailed description of what pokerth_acounting does for the more curious people is this:
First we run a script called start_set.sh that brings up the pokerth game program, then 5 seconds later we start the pokerth_accounting program.  This allows  pokerth time to create a new sqlite log file.  poketh_accounting then looks in the log_file directory to find the last created log file and open it and starts pooling it every 5 secounds, waiting to see a change in the game number to change that indicates you have started a new game on pokerth.  pokerth_accounting will monitor any game played on pokerth including local or network games.   When the game starts pokerth_accounting looks for changes in the last hand played.  When a hand completes pokerth_accounting looks at changes in player #1 (you) to see if it has changed in the negative direction.  If it detects a loss in your present holdings from the last hand,  it then looks at the changes in the rest of the players to determine who we owe money to.  When it finds each winner we owe money to (some times more than one) poketh_accounting sets up a transaction to each of these players for the funds you owe them.  At this time the transaction funds are sent to the Stellar network with the created asset funds of "CHP" and also recorded in another sqlite database with details as described above for later local analisis. We also detect if player #1 (you) have won any funds in the last hand.  When this is detected we just make local acounting of who we won the money from so we can later determine if these loosers sent us the correct funds for that game.  This process continues through out the game until a new gameID number is detected or if pokerth_accounting detects that pokerth proccess is no longer running.  At this point in pokerth_accounting in it's present configuration, shuts down.  To play another game you have to restart both pokerth and pokerth_accounting in the same sequence as described above.  And that's about all pokerth_accounting does at this time.

## What advantage does P2P poker have?  
In peer to peer poker from now on we will call P2P poker, we have several advantages over present day website centralized poker.
1. Using uncentralized cypto currency and transaction methods with no name money transactions that can't be interrupted taken away or stopped by any governments or stolen by any central gaming agency.  With no need for direct connection to a real bank account ever really needed.
2. You don't have to pay the rake fee's charged by the central gamers like pokerstars.com and others. It's real free poker.
3.  You can play in any currency that is auto or manually converted in Stellar at very low rates of exchange
4. You can play micro pot games of less than 1 cent pots with almost no transaction fees (estimates of $1usd for 100 years or a lifetime of gaming or less when real value assets are used in play)
5. In my opinion this is also a much better way of score keeping over the present ranking system used in pokerth with pokerheros.com.  With this method of accounting, you can also exit a game early with positive chips like you would in a real game and come out ahead even if you wouldn't get a high score in the rankings as seen now.
6. With your Stellar or Ripple account if desired you can publish your account and show your friends how much real or imaginary money you made in pokerth.  This is my planed method to show or lookup true poketh player rankings in the future.
7. On the other hand if you don't want the IRS or your wife to catch you at how much money you are making (or loosing)  in your Internet poker playing.  Then you can keep all this info secrete as there is no tie to your real name or address at all that can be tracked by anyone if desired.  Stellar accounts are just numbered accounts with no name required to move or collect funds much like Bitcoins.

## Why did we choose Stellar.org network as a transaction method?
Stellar has almost everything we desire in Internet money transactions needed in poker.  It's fast with transaction speed around 10 seconds or less that enables us to transact in real time on every hand.  It also is much like Bitcoin in that all it requires is two big numbers to setup an encrypted transaction.  One being the big number letter account number and the other is the secrete number.  There is no need for names or address or ID photos needed like a bank needs that can be tracked or closed down.  It's uncentralized much the same as bitcoin but different.  We originaly planed to use Bitcoin transactions but due to the speed of a bitcoin transaction being about 20 minutes to as much as one hour, we found it too slow for real time poker playing.  Stellar also has built in escrow multi-sign much like Bitcoin has that will also be used in the planed later released versions of our P2P poker systems.



## What is needed to run pokerth_accounting.rb?
I developed pokerth_accounting.rb on Linux Mint using ruby. The program package itself at this time is very small at about 600kb bytes that can be viewed and edited to suit your needs if desired.  The other needed added dependancies are also small so don't need much additional disk space maybe 10mb.  As far as hardware, even an old 1.5ghz single core cpu system with 1Gb mem should run the complete package just fine if running under Lubuntu or other similar type Linux system.   I have no exact plans to figure out how this can also be ran directly on a windows system at this time, but I'm sure it will work as ruby does run on windows and I have attempted to try to use ruby functions that should be cross compatable.  As it is demonstrated in the videos, you can run it now inside Virtualbox that would allow you to run it on most any system that supports Virtualbox that includes Windows and even Apple systems.

## Future features of pokerth_accounting
This present release of pokerth_accounting is a bare bones proof of concept.  Stellar also has the feature of built in uncentralized escrow that I would like to utilize at some point in the near future.   With the present system we have to trust that the other players play fair but later with escrow we will prevent any way for other players to cheat or even accidentally fail to send funds.  A  start up deposit to the escrow account will be done before the game to ensure payments will be made after game is completed.  After the game completes or when a player leaves the game the deposited funds will be released to the players that won it or back to you if you end up the winner or exit the game before loosing all your deposited money.   Also when real money and big money is involved there will be more people working on cheating so we will also have to look into setup of crypto card dec.  This will prevent even people on the pokerth server side from having any method of seeing or manipulating card values.  I have done some research on this and it does seem possible with the algorithms and code called Mental Poker https://en.wikipedia.org/wiki/Mental_poker that have already been published with open source libs available for some time now.  In future releases When we see what assets we want to play, with what people we see on the table, we will be able to just click on it and start the game much the same as we do now in Internet play on pokerth.  All the transaction parts should be effortless and invisible from the users perspective.  All these future additions need to be planed out I hope at least in part by others other than myself.  I'm only here as the seed to provide the ideas and possibilities and to provide my skills in making the impossible possible.   Some of these features may never come to pass as they are only in my imagination.  But I have lots of time so you never know and who's to say I have to do it alone.  Some of these features are already active and functional on the new version of pokerth_accounting. see features list above for what is presently working in this package.  

##Present known bugs Updated Aug 6, 2015:
Bug #1 if you exit a game when you still have funds or not without letting pokerth run one hand without you loosing chips, the last winner of your last lost chips will not get payment and your local logs will not show the transaction.  The work around for this problem is to wait out one hand without any bets before you exit the game.

Bug #2 when you are playing with only 2 people or down to the last 2 people in a game, there will never be an opertunity to wait out a hand that has no losses due to big blind and small blind cost on each hand so bug #1 will again cause the last big blind or small blind  cost to not be paid to the last player.  only work around for this is you have to play to the end if you are the last 2 players or accept that the last fee's or blinds will not be paid to the winner.  We have not yet found a solution for this due to the contents of pokerth log files being delayed by one hand.  We may need to branch a different version of pokerth to correct this and we don't want to do that at this time.

Bug #3 If you run a local game played against the computer at very high speed settings like 11 and let the computer play against itself.  This will create hand speeds of 10 hands per second or more.  With very fast play with present default log pool rate now set at 2 times per secound this will cause errors in accounting data with missed transactions.  The Work around is make sure when you play even with real people that the pool rate can keep up with the real rate of play.   

 
## Conclusion
At present this is just a prof of concept that can now be tested with the primitive code that I have now created at this point to see if people will start to accept this new method of real or fake money P2P poker playing and accounting method over the present ranking and score keeping system now used on pokerth.  It all looks fun and exciting to me and I hope it is for some of you as well.
Contact us at: freenode IRC #stellar-dev  https://kiwiirc.com/client/irc.freenode.net/#stellar-dev if you have any other questions or ideas to make improvements.