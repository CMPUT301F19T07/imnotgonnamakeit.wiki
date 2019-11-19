## User stories which are done are bolded and explained beneath each one:

### 12/17 User Stories are bolded (~70%) 

### Moods

_**US 01.01.01**_
<br/>**As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional reason, and optional social situation**
* This functionality is all done. Can add a mood event with all these attributes. 

_**US 01.02.01**_
<br/>**As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view**
* This functionality is all done. The emojis are all on the listview and consistent. 
* we added a light colored background based on the mood 

_**US 01.03.01**_
<br/>**As a participant, I want to view a given mood event and all its available details**
* This functionality is all done. Can swipe and click view to see details. 
* Need to add photo and map functionality. 

_**US 01.04.01**_
<br/>**As a participant, I want to edit the details of a given mood event of mine**
* This functionality is all done. Can swipe, click edit, and edit the mood. 

_**US 01.05.01**_
<br/>**As a participant, I want to delete a given mood event of mine**
* This functionality is all done. Can swipe, click delete, and delete the mood.

### Other Mood Details

_**US 02.01.01**_
<br/>**As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words)**
* This is done. Can add reason up to 20 char and max 3 words. 

_US 02.02.01_
<br/>As a participant, I want to express the reason why for a mood event using a photograph
* Can click add photo when adding or editing to take a photo on the camera which appears on screen.
* In progress, fixing bugs saving photos from camera and album. 

_**US 02.03.01**_
<br/>**As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd**
* Done using a drop down

### Profile

_**US 03.01.01**_
<br/>**As a user, I want a profile with a unique username**
* Login and signup is done. 

### Mood History

_**US 04.01.01**_
<br/>**As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first)**
* Mood history is sorted based on date and time already. complete. 

_US 04.02.01_
<br/>As a participant, I want to filter my mood history list to show only mood events with a particular emotional state 
* In progress. Filter functionality works but the action menu holding filter needs to be reformatted.

### Mood Following and Sharing

_**US 05.01.01**_
<br/>**As a participant, I want to ask another participant to follow their most recent mood event** 
* This is done. Can request to follow someone. 
* Need to deal with some edge cases such as not allowing user to follow them self and not allowing user to request to follow another person more than once. 

_**US 05.02.01**_
<br/>**As a participant, I want to grant another participant permission to follow my most recent mood event**
* This is done. Can accept request from another user. 

US 05.03.01
<br/>As a participant, I want to view as a list the most recent mood events of the other participants I am granted to follow, sorted by date and time, in reverse chronological order (most recent coming first) 

### Geolocation and Maps

**US 06.01.01**
<br/>As a participant, I want to optionally attach my current location to a mood event 
* Done. We have chosen not to display the location in the mood details because the location is just a set of coordinates which does not provide much useful information to the user.

US 06.02.01
<br/>As a participant, I want to see a map of the mood events (showing their emotional states) from my mood history list (that have locations) 

US 06.03.01
<br/>As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my mood following list (that have locations) 

<br/><br/><br/><br/>
`imnotgonnamakeit: tracking your moods, and sharing with your friends!`
<br/>`Copyright (C) 2019 Xiaole Zeng, Rehab El-Hajj,Jungu Liu, Davina Kam, Christian Lo, Yuning Guo`
