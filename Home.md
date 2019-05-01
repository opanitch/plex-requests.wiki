# Plex Requests Wiki

Welcome to the Plex Requests Wiki.  Below you will find a brief intro in to what this project aims to solve and the proposed solution.  Feel free to contact the Mod if you'd like to contribute to the project @ oreokid200@gmail.com

## The Problem
The Drobo5N Plex Library run by Plex user `opanitch` is pretty popular with its Users.  They make requests for new additions all the time, either verbally or through text and email.  Sometimes, requests fall through the cracks as memory is only so good at retaining every detail of social interactions.

## The Solution
TL;DR: Create a web app which Users from Drobo5N Plex Library can make new requests to be stored in the app.

Verbose: Create a web app which utilizes a Form to allow Users to make a Request for a movie to be added to the Drobo5N Plex Media Library.  There will also be a list of Current Requests shown to the User.  As the User enters their Request in to the form, their input will be compared against the IMDB movie database to ensure a real movie was entered, and also against the current Request List to make sure duplicates are counted properly.  The User will have to enter either the Plex User Name or email address associated with the PML in order to submit the form.  This will avoid spam and unauthorized Users from delaying real User requests.  In addition to the Form and Request List, there will be a Library List that will display the current items in the Plex Media Library.  This list will be sort-able and searchable by NAME/TITLE, DATE ADDED, TYPE, and REQUESTED BY.  The Library List will also be used to mark items in the Request List as completed. Once an item is identified by the Library List as completed, that result should be marked in the database so the calculation only happens once.

## Key Features

**NOTE:** (to be linked to their own page in the future)

* A **Submission Form** allows Users to make a _`Request`_ for additions to the Plex Library.
* A **Request List** to show the current list of _`Requests`_ still not fulfilled.
* A **Library List** to allow Users to quickly search/sort _`Plex Library Items`_ without opening the Plex App