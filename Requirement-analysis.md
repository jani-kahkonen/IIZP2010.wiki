# About this document

This document is a "living document", that is constantly updating. It is a rough requirement analysis frame. It's structure can and must be modified! The goal is to create a document, which combines service model and software design.


## XXXXXX-service/software requirement analysis

Document version 1.0

### Classification of material

Private/Public

### Permissions

Who owns the document?



## Content

Table of contents ?


## Introduction

  * What is the purpose of this document? 
  * What is it about ? 
  * Important to know
  * Essential to the reader ?

### Short product/service description

  * What is expected of this product/service? In short
  * Customer stories

### Client

  * Who's the client, contact information ?
  * If the information is in the project plan, link here!

### Supplier

  * Who is the supplier, contact information ?
  * If the information is in the project plan, link here!

### Timetable

  * What are we initially going to do and when ?
  * Would be good if this was part of the project plan ?

| Sprint | Start | Finish | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Customer profile meetings | 1.2.2017 | 12.2.2017 |  | P3 |
| Stakeholder meeting | 13.2.2017 | |  | P4 |
| Preview | 25.2.2017 | |  | P1 |
| Present the requirement analysis | 28.2.2017 | 12.2.2017 |  | P1 |

## Stakeholders and customers for service/software 

### Stakeholders

https://en.wikipedia.org/wiki/Stakeholder_analysis

Who is interested in the service/software or who has something to say about the development ?

  * Mungo consulting Oy, Service provider
  * RahoittajaA, Company shareholder, Bankoman Oy, owns 55 %
  * RahoittajaB, Company shareholder, Mauri Bosse, owns 5 %
  * TuotantotiimiA, fe. Employees, Kalle, Kille, Pelle ja Pöppö
  * SuurAsiakasA, NordMan Oy, business customer
  * SuurAsiakasB, Bill Cates Ikkunatehdas, business customer
  * AsiakasRyhmäX, Retirees
  * AsiakasRyhmäZ, Emigrants
  * Bad Man, Bully
  * Snake Consulting Oy, Rival
 
## Stakeholder map

![](https://www.lucidchart.com/publicSegments/view/afbaa205-0924-40f8-a0a1-96e281aafcf5/image.png)

  * [Who are the stakeholders?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)


## General Customer Journey

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Going through the service path with named stakeholder members.


  *  [What is a service path?](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)

## Customer Profiles

  * Customer 1, Mauno Mainio, 67, retiree, Vierumäki, from Northern-Savo (Math teacher)
  * Customer 2, Riku Rikas, 30, IT Entrepreneur, unknown, from nomands land 
  * Customer 3, Siiri Koikkalainen 99, great-grandmother, Hankasalmi, (Blind)
  * Customer 4, John Rambu, 55, unknown, Helsinki, (Bad Man)
  * Customer 5, 
  * Customer 6

## Customer Journey Maps

  * Expand description  ?

## Service Domain areas

What type of domains the service/software can be divided to.

Is there different versions for different platforms? If so, what?

  * Desktop version ?
  * Mobile version ?
  * Field version ?  

Different sections of the software ?

  * Control panel ?
  * Database-services ?
  * User interface ?
  * Authentication ?
  * Billing ?

## The most important features

  * List of the main features
  * What are the core features ?
  * [Check MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### Feature 1

  * Description
  * Requirements for this feature ?
  * User interface view ?
  * Note in testing

### Feature 2

  * Description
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


