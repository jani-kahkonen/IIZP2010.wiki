# About this document

This document is a "living document", that is constantly updating. It is a rough requirement analysis frame. It's structure can and must be modified! The goal is to create a document, which combines service model and software design.


## Drug ID-software requirement analysis

Document version 1.0

### Classification of material

Public

### Permissions

Group F



## Content

Table of contents ?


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
|  |  |  |
|  |  |  |
|  |  |  |

## Stakeholders and customers for service/software 

### Stakeholders

https://en.wikipedia.org/wiki/Stakeholder_analysis

Who is interested in the software or who has something to say about the development ?

  * Group F, Service provider
  * JAMK University of Applied Sciences, Sponsor
  * Marko Rintamäki and Matti Mieskolainen, Teachers 
  * Nursing students, End users 
  * Hannelle Tyrväinen, Drug expert
  * Eila-Marjatta Rahunen and Niilo Kuokkala, Clients
 
## Stakeholder map

![](https://www.lucidchart.com/publicSegments/view/afbaa205-0924-40f8-a0a1-96e281aafcf5/image.png)

  * [Who are the stakeholders?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)


## General Customer Journey

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Going through the service path with named stakeholder members.


  *  [What is a service path?](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)

## Customer Profiles

  * Iina Innokas is 20 years old nursing student who has just started her studies. She graduated from high school and has some basic knowledge of biology and chemistry. She is interested in learning about drugs, but doesn't have that knowledge just yet. She needs practice in all drug related areas. She is also very busy, so the learning tool needs to be easy and fast to use.
  * Olli Opiskelija is 22 years old 2nd year nursing student. He already has some basic knowledge about drugs, but he still has a lot to learn. He can beat the easiest level of the drug ID game with relative ease and is now mainly using the second difficulty setting. He still feels like he has a lot to learn and needs an effective and challenging learning tool. 
  * Veera Valmistuva is 23 years old nearly graduated nursing student. She already has a lot of knowledge and even some hands on experience in different drugs. She knows all the basics, but there are still some expert level things she needs to practice on. She needs a learning tool that can teach her more than just the basics. 
  * Heli Hoitaja is 26 years old fully graduated nurse. She is already working, so she is in contact with drugs on a daily basis. She is thinking about taking her education further and becoming a doctor. She needs a learning tool that keeps her skills sharp.

## Customer Journey Maps

  * Expand description  ?

## Service Domain areas

The software is a web based browser game. It can be used on a computer or on mobile devices.


Different sections of the software ?

  * Login screen
  * Home page
  * Game
  * High score
  * Authentication ?

## The most important features

  * Identifying different drugs and their components
  * Simple drug calculations
  * What are the core features ?
  * [Check MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### Login

  * Facebook
  * User created profile
  * User interface view ?
  * Note in testing

### High Score

  * You can see the top five high scoring players
  * Requirements for this feature ?
  * UI view ?
  * Note in testing

### Feature 3

  * Description
  * Requirements for this feature ?
  * UI view ?
  * Prototype view ?
  * Note in testing

### Feature 4

  * Description
  * Requirements for this feature ?
  * UI view ?
  * Prototype view ?
  * Note in testing

## Use cases

### The most important use cases in a picture

![](https://www.lucidchart.com/publicSegments/view/6994e113-aa9d-4eeb-ab5d-edc605b604ef/image.png)

### Use case 1

   * [Registeration](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Use case 2

   * [Changing password](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Use case 3

   * [Example 3](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Use case 4

   * [Example 4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## Risks

   * Identify the risks about the service/sofware.
   * [Risk management](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Requirement ID | Description | Type | Section | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Sudden increase in users, for example during an exception | - | P1 |
|RISK002| The usability of the service is low during heavy traffic | Functional |  | P5 |
|RISK003| The usability of the service with a slow net connection | Functional | - | P3 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial

## Functional Requirements

  * In this section we can bring up important requirements, which are good to keep in mind!

| Requirement ID | Description | Type | Section | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| The service has to work on Android from version 4.x | Technical | "ASAP"-production team | P1 |
|YVA0002| The service has to work on Windows Phone | Execution |  "ASAP"-production team | P2 |
|YVA0003| The service has to work on Windows 95, because the boss has it installed! | Execution |  "ASAP"-production team | P5 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial

## Identified Functional Requirements

| Requirement ID | Description | Type | Section | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001|  | Functional | "ASAP"-production team | P1 |
|VAT0002| User can change the password when needed | Functional |  "ASAP"-production team | P5 |
|VAT0003| After changing the password the user doesn't have to log in again | Functional |  "ASAP"-production team | P3 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial


## Identified Quality/Non-Functional Requirements

  * [Examples of information security requirements](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Requirement ID | Description | Type | Section | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| The service has to scale for 1000 users for a moment | Scaling | "ASAP"-production team | P1 |
|VAL0202| The service availability has to be 99.1 % | Stability |  "ASAP"-production team | P5 |
|VAL0203| User information is decrypted | Information Security |  "ASAP"-production team | P3 |

  * How to read the chart: P1 = Very important, P3 = Essential, P5 = Trivial

### Usability

  * What must be taken into account ?
  * Customer wishes ?
  * Technological domains/things, that affect usability?

# User interface prototype


### Prototype introduction

   * Links to the prototype environment
   * Information needed for the examination of the prototype


## Service/software architecture

  * This section can be included as a part of the technical plans. 
  * It's still good to describe the overall production and it's problems in the requirement analysis.
  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Real life example](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### Class Proposal

  * Usually part of a more detailed planning
  * Can be referred with links

  * Identified class proposals

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### Class Diagram

  * Only a rough description necessary ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Sequence Diagram

  * Sequence diagrams are a good way to show other things as well

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Deployment Diagram

  * Could be one of the most useful UML-descriptions in the requirement analysis ?
  * How will the service/software work as part of the old implementation?
  * How will the existing system work?

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Risk-based pretesting plan 

### Identified risks and test targets

  * Risk -> Testing need
  * Requirement -> Testing need


##  Publishing plan and prioritizing

Publishing order isn't always linear. [See Critical path](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Sometimes it can feel like that: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Functions and implementation order

  * Feature 1 - March 2019
  * Feature 3 - April 2019
  * Feature 5 - May 2019
  * Feature 2 - September 2019
  *     


### Prioritizing 

## Standards and sources

  * ISTQB
  * IPMA
  * etc..



# Sources

# Sources

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

* [Maamassa-Info palvelun vaatimusmäärittely](https://data.controla.fi/massainfo/)


