## Technical Description

Version 1.0

Public

## Introduction

This document is the technical description for the Drug ID game. The game is developed for the IIZP2010 systems project course. The developers of the game are the members of Group F. 

## General Description

Drug ID game is meant for the nursing students to help them learn to identify different drugs and their components. The game is meant to be easily accessible, so it's a browser based game. The user has to have a Facebook account in order to login the game. The game can be played with a desktop computer and mobile devices as long as they are connected to the internet.

## Used Technologies

The game is made with html, PHP and JavaScript languages. The reason behind the chosen languages is that the game has to work on several different devices, so it was decided that the simplest way to do that is to make the game work in a web browser. This also makes the game easily accessible because it doesn't require the user to install anything on their devices.

The game uses a database which is made using SQL. This language was chosen because it is the same language used in another course the developers of this game were taking at the same time.

## The most important technical solutions

Facebook login service

## General software architecture

  * Services
  

## Interfaces

  * User interface - User types in their Facebook login information to login to the game. Rest of the games functions are accessed using a mouse when played on a computer or a touchscreen when played on a mobile device. Different menus open when the user clicks on them. In the game mode the user swaps pieces of information by first clicking on the piece they want to move and then click on the other piece they want to swap it with.
  * Software interface - the languages and codes that the applications use to communicate with each other and with the hardware.
  * [Example](https://virkailija.opintopolku.fi/koodisto-service/swagger/index.html)



  
## Runtime environment description

  * The game is running from the Heroku cloud application platform. The high score list is kept on JAMK's Student server.


## Database description

![ER Chart](http://student.labranet.jamk.fi/~H9281/kuvat/Tietokanta%20uml%20malli.png)

## 


## Testing environments

The game is tested on different devices and operating systems. Testing with a computer is done on Windows 7 and Windows 10 operating systems with different browsers, including Chrome, Edge, Firefox and Opera. On mobile devices the the game is tested on IOS and Android operating systems and on Windows Phone.