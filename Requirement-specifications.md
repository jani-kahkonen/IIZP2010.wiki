# About this document

This document is a "living document", that is constantly updating. It is a rough requirement analysis frame. It's structure can and must be modified! The goal is to create a document, which combines service model and software design.


## Drug ID-software requirement analysis

Document version 1.0

### Classification of material

Public

### Permissions

Group F

## Introduction

The purpose of this document is to analyse the requirements for the software. This document contains a short description about the product and the people involved with the product. There is also a list of different features and short descriptions about them. We've also identified possible risks this project might face and how to deal with them.

### Short product description

The product is a game meant to help nursing student identify different drugs and their components. The game will be a web based browser game. The game will have different difficulty levels ranging from starting students to graduated students. The game can be played using a browser on computer or on mobile devices.

### Client

  * JAMK School of Health and Social studies
  * Niilo Kuokkanen, Eila-Marjatta Rahunen

### Supplier

The supplier for the software is the Group F from the systems project class IZP2010. Group F consists of five people: Harri Vastamäki, Jani Kähkönen, Mikko Tella, Simo Salonen and Toni Pajukanta. All five people of the group are second year students at JAMK University of Applied Sciences.

### Timetable

  * What are we initially going to do and when ?
  * Would be good if this was part of the project plan ?

| Sprint | Start | Finish | 
|:-----:|:-----:|:-----:|
| Translating documents | 11.1.2016 | 1.2.2016 |
| Customer profile meetings | 28.1.2016 | 28.1.2016 |
| MockUp presentation | 15.2.2016 | 15.2.2016 |
|  |  |  |
|  |  |  |

## Stakeholders and customers for service/software 

### Stakeholders

https://en.wikipedia.org/wiki/Stakeholder_analysis

People interested in the software.

  * Group F, Service provider
  * JAMK University of Applied Sciences, Sponsor
  * Marko Rintamäki and Matti Mieskolainen, Teachers 
  * Nursing students, End users 
  * Hannelle Tyrväinen, Drug expert
  * Eila-Marjatta Rahunen and Niilo Kuokkala, Clients
 
## Stakeholder map

![](http://student.labranet.jamk.fi/~H9575/IZP2010/stakeholders.png)

  * [Who are the stakeholders?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)

## Customer journey map

![](http://student.labranet.jamk.fi/~H9575/IZP2010/customerjourney.png)

## Customer Profiles

  * Iina Innokas is 20 years old nursing student who has just started her studies. She graduated from high school and has some basic knowledge of biology and chemistry. She is interested in learning about drugs, but doesn't have that knowledge just yet. She needs practice in all drug related areas. She is also very busy, so the learning tool needs to be easy and fast to use.
  * Olli Opiskelija is 22 years old 2nd year nursing student. He already has some basic knowledge about drugs, but he still has a lot to learn. He can beat the easiest level of the drug ID game with relative ease and is now mainly using the second difficulty setting. He still feels like he has a lot to learn and needs an effective and challenging learning tool. 
  * Veera Valmistuva is 23 years old nearly graduated nursing student. She already has a lot of knowledge and even some hands on experience in different drugs. She knows all the basics, but there are still some expert level things she needs to practice on. She needs a learning tool that can teach her more than just the basics. 
  * Heli Hoitaja is 26 years old fully graduated nurse. She is already working, so she is in contact with drugs on a daily basis. She is thinking about taking her education further and becoming a doctor. She needs a learning tool that keeps her skills sharp.


## Service Domain areas

The software is a web based browser game. It can be used on a computer or on mobile devices.


Different sections of the software

  * Login screen
  * Home page
  * Game
  * High score

## The most important features

  * Login service
  * Identifying different drugs and their components
  * Simple drug calculations

### Login

  * Facebook
  * Twitter

### Main menu

  * Start a new game
  * View high score list
  * Read how to play -instructions

### High Score

  * You can see the top five high scoring players
  * Game counts the streak of right answers

### Difficulty levels

  * Four different difficulties

### Game screen

  * Arrange information into correct order
  * The amount of information depends on difficulty level
  * Drug calculation tasks

## Use cases

### The most important use cases in a picture

![](http://student.labranet.jamk.fi/~H9575/IZP2010/usecase.png)


## Risks

   * Identify the risks about the service/sofware.
   * [Risk management](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Requirement ID | Description | Type | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|RISK001| Login service is unavailable | Functional | P1 |
|RISK002| Can't load information from the database | Database | P1 |
|RISK003| The questions aren't randomizing properly | Coding | P3 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial

## Functional Requirements

  * In this section we can bring up important requirements, which are good to keep in mind!

| Requirement ID | Description | Type | Priority | 
|:-----:|:-----:|:-----:|:-----:|
|YVA0001| The game has to work on mobile devices | Functional | P1 |
|YVA0002| The game has to work on desktop computers | Functional | P1 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial

## Identified Functional Requirements

| Requirement ID | Description | Type | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001| The game randomizes the questions | Coding | P3 |
|VAT0002| The game saves the high scores | Coding | P5 |
|VAT0003| User can login with Facebook or Twitter | Functional | P1 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial

### Usability

  * The game is usable on mobile devices
  * The game is usable on web browsers

## Risk-based pretesting plan 

### Identified risks and test targets

  * Risk -> Testing need
  * Requirement -> Testing need


##  Publishing plan and prioritizing

Publishing order isn't always linear. [See Critical path](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Sometimes it can feel like that: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Functions and implementation order

  * Game - March 2017
  * Login - March 2017
  * High score - April 2017


### Prioritizing 

## Standards and sources

  * ISTQB
  * IPMA
  * etc..



# Sources

# Sources

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

* [Maamassa-Info palvelun vaatimusmäärittely](https://data.controla.fi/massainfo/)


