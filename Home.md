## About 574BandOfBrothers

This repo is created for the Boğaziçi University, Software Engineering - 574 (Software Development As a Team) class. The app will be published at [Landing - Temporary](https://swe574.godaddysites.com) or [Landing - Final](https://www.memoriae.online).

## About Memoriae
This wiki is an index of documentations for the Memoriae Project. 

## 1. Terminology

1. Story: The memories created by the users.

2. Story Title: The stories in the system should be targeted by at least one **annotation**. The creators of the stories should assign titles as targets to their stories if they do not target their stories, that will be the target of the story. Story title is the **default annotation** for stories.

## 2. References

1. [Web Annotation Data Model](http://www.w3.org/TR/annotation-model/)
2. [Web Annotation Vocabulary](http://www.w3.org/TR/annotation-vocab/)
3. [Web Annotation Protocol](http://www.w3.org/TR/annotation-protocol/)
4. [Embedding Web Annotations in HTML](https://www.w3.org/TR/annotation-html/)
5. [Selectors and States](https://www.w3.org/TR/selectors-states/)
6. [FindText API](http://www.w3.org/TR/findtext/)

## 3. Functional Requirements

### 3.1 Registration

A. Users shall register to system with their email, username and a password.
B. Users shall request for their usernames with their e-mails when they cannot remember their usernames. The system shall send e-mail regarding forgotten usernames.
C. Users shall be able to reset their passwords.

### 3.2 Profile

A. Users shall change their profile password.
B. Users shall change e-mail information attached to their profile.
C. Users shall edit and save their personal information.

### 3.3 Story

A. Users shall create stories from scratch. If Users sign in to the app they shall see "New Story" Button on the website.
B. Users shall set titles to their stories.
C. Users shall take images and videos in the app.
D. Users shall upload media to embed in their stories.

### 3.4 Annotations
A. Users shall select text from the stories and create annotations. 
B. Users shall add story for an annotation. 
C. Users shall edit annotations if they are the owner.
D. Users shall view annotations related to stories.

### 3.5 Search & Listing
A. The users shall sort and filter the stories they can access according to the creator, The story creation and modification time, The annotation types, The annotation count.
B. The sorting shall be ascending or descending
C. Default sort and filtering shall be made by based on Latest, Top, Today, Time.
D. Users shall search story titles with text.
E.  Users shall search story context with text.

## 4. Non-functional Requirements

A. Back-end and application programming interface of the system shall be implemented using Node.js.
B. Applications of the system shall be implemented using React Native.
C. Javascript shall be programming language.
D. MongoDB shall be used as database management system.


## Mock-ups

We have used Marvelapp for our mock-ups. All future development should be made according to created mock-ups. And new features should be visualised in Marvelapp

https://marvelapp.com/6ec96cb