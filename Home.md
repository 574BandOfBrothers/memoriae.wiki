## About 574BandOfBrothers

This repo is created for the Boğaziçi University, Software Engineering - 574 (Software Development As a Team) class. The app will be published at [Landing - Temporary](https://swe574.godaddysites.com) or [Landing - Final](https://www.memoriae.online).

## About Memoriae
This wiki is an index of documentations for the Memoriae Project. 

## 1. Terminology
* User: Registered people who accesses and uses the application.

* Story: The living memory items created by the users.

* Annotation: An Annotation is relationship between resources. 

## 2. References

1. [Web Annotation Data Model](http://www.w3.org/TR/annotation-model/)
2. [Web Annotation Vocabulary](http://www.w3.org/TR/annotation-vocab/)
3. [Web Annotation Protocol](http://www.w3.org/TR/annotation-protocol/)
4. [Embedding Web Annotations in HTML](https://www.w3.org/TR/annotation-html/)
5. [Selectors and States](https://www.w3.org/TR/selectors-states/)
6. [FindText API](http://www.w3.org/TR/findtext/)

## 3. Functional Requirements

### 3.1 Registration
* Users shall register to system with their email, username and a password.
* Users shall request for their usernames with their e-mails when they cannot remember their usernames. The system shall send e-mail regarding forgotten usernames.
* Users shall be able to reset their passwords.

### 3.2 Profile

* Users shall change their profile password.
* Users shall change e-mail information attached to their profile.
* Users shall edit and save their personal information.

### 3.3 Story

* Users shall create stories from scratch. 
* Users shall set titles to their stories.
* Users shall take images and videos in the app for stories.
* Users shall upload images and videos from gallery for their stories.
* Users shall edit or delete stories if there is no annotation in it and they are the owner.
* Users shall list their stories in profile page.

### 3.4 Annotations
* Users shall select text from the stories and create annotations. 
* Users shall add story for an annotation. 
* Users shall edit or delete annotations if they are the owner.
* Users shall view annotations related to stories.
* Users shall list their annotations in profile page.


### 3.5 Search & Listing
* Users shall list and sort stories according to the creator, the story creation time, the annotation type, the annotation count.
* Users shall search stories by titles and context with keywords.

## 4. Non-functional Requirements

* Back-end and application programming interface of the system shall be implemented using Node.js.
* Applications of the system shall be implemented using React Native.
* Javascript shall be programming language.
* MongoDB shall be used as database management system.


## Mock-ups

We have used Marvelapp for our mock-ups. All future development should be made according to created mock-ups. And new features should be visualised in Marvelapp

https://marvelapp.com/6ec96cb