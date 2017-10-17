## About 574BandOfBrothers

This repo is created for the Boğaziçi University, Software Engineering - 574 (Software Development As a Team) class. The app will be published at [Landing - Temporary](https://swe574.godaddysites.com) or [Landing - Final](https://www.memoriae.online).

## About Memoriae
This wiki is an index of documentations for the Memoriae Project. Which may be considered as an annotation tool for living memories. 


## 1. Terminology

The following definitions extends the definitions defined by the web annotation vocabulary.

1. Story: The annotation body written by the profiles created by users.

2. Story Title: The stories in the system should be targeted by at least one annotation. The creators of the stories should assign titles as targets to their stories if they do not target their stories, that will be the target of the story. Story title is the default annotation for stories.

## 2. References

1. [Web Annotation Data Model](http://www.w3.org/TR/annotation-model/)
2. [Web Annotation Vocabulary](http://www.w3.org/TR/annotation-vocab/)
3. [Web Annotation Protocol](http://www.w3.org/TR/annotation-protocol/)
4. [Embedding Web Annotations in HTML](https://www.w3.org/TR/annotation-html/)
5. [Selectors and States](https://www.w3.org/TR/selectors-states/)
6. [FindText API](http://www.w3.org/TR/findtext/)

## 3. Functional Requirements

### 3.1 Registration

1. Users shall register to system with their email, username and a password.
2. Users shall request for their usernames with their e-mails when they cannot remember their usernames. The system shall send e-mail regarding forgotten usernames.
3. Users shall reset their passwords. The system shall send a link via their e-mail.

### 3.2 Profile

1. Users shall change their profile password.
2. Users shall change e-mail information attached to their profile.
3. Users shall edit and save their personal information.

### 3.3 Story

1. Users shall create annotation bodies as stories from scratch. If Users sign the website in, they shall see "New Story" Button on the website.
2. Users shall set titles to their stories. By default, every story (annotation body) is annotated by thier titles. The annotation is textual.
3. Users shall create other annotations besides their titles. (default annotation)
4. Stories shall embed external or internal resources.
5. User shall upload media to embed to their stories.

### 3.4 Annotations
1. Users shall select text from the stories and create annotations. 
2. Users shall add story for their annotations. 
3. The requirements under **Story** section is also valid for creating annotation body for the annotation created with selecting text from stories.

### 3.5 Sort & Filter
1. The users shall sort and filter the stories they can access according to:
    * The creator
    * The story creation and modification time
    * The annotation types
    * The annotation count
2. The sorting shall be ascending or descending

### 3.6 Default Sort & Filter
1. Default sort and filtering services shall be accessible for users via homepage. The services are:
    * Latest
    * Top
    * Today
    * Map
    * Time
2. Latest stories shall be shown at homepage.

### 3.7 Search

1. Users shall search story titles with text.
2. Users shall search story context with text.

## 4. Non-functional Requirements

1. Back-end and application programming interface of the system shall be implemented using Node.js.
2. Applications of the system shall be implemented using React Native.
3. Javascript shall be programming language.
4. MongoDB shall be used as database management system.


TBD | Possible additions:
~~User shall rate items on the application.~~
~~Users shall see list of top rated items according to time of entry in descending order.~~
~~User shall create annotations not just on artefacts but also on items. (No tourist focus?!)~~

## Mock-ups

We have used Marvelapp for our mock-ups. All future development should be made according to created mock-ups. And new features should be visualised in Marvelapp

https://marvelapp.com/6ec96cb