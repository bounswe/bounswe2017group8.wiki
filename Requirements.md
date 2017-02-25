# 1. Glossary

<b>Non-user:</b> A person who is browsing the website but has not logged in with a valid account. This person has limited access to the content of the website.<br/>

<b>User:</b> A person who has logged in with a valid account. This person has full access to the content of the website.

<b>Valid username:</b> A unique username that is at least 5 characters and at most 16 characters long, starts with an English letter and only contains alpha-numeric characters, underscore and hyphen.<br/>

<b>User profile:</b> A page exclusive to each registered user, which contains the information presented by that user.<br/>

<b>Profile picture:</b> A picture that may be provided by the user, which will be shown in the user's profile and the comments he/she makes.<br/>

<b>Concerts diary:</b> A list of concerts a user has attended in the past, that will be shwon in his/her profile.<br/>

<b>Concerts wishlist:</b> A list of concert a user intends to attend, that will be shown in his/her profile.<br/>

<b>Concert page:</b> A page, that can be created by any user, which contains information about a particular concert that will be held or that has been held.<br/>

<b>Semantic tag:</b> A keyword that can be associated with concerts, which will help the system find similar concerts and create better search results and recommendations.<br/>

<b>Comment:</b> A message by a registered user, that can be added to a concert page and rated by other registered users. The identity of the user is shown alongside the message.<br/>

<b>Semantic search:</b> A search method that will allow users to search for concerts contextually without specifying exact information like locations, artists etc.<br/>

<b>Location based search:</b> A search method that will allows users to find concerts which will be held in a specific area, like the city of Athens, district of Manhattan etc.<br/>

<b>Simple search:</b> A search query that does not explicitly state filters to be included. The system may automatically associate some keywords with filters, such as associating the 'Sezen Aksu' keyword with artist filter.<br/>

<b>Advanced search:</b> A search query made through the advanced search interface that explicitly states different filters like location, date or artists.<br/>

<b>Concert history:</b> A list of concerts associated with each user, that includes the concerts in the past that the user has marked as attended.<br/>

<b>Sharing options:</b> A set of options, configurable through the profile page, that states whether a piece of personal information is to be shown to the public or not.<br/>

<b>Off-line backup:</b> A backup of the database that is kept in a physical storage medium inaccessible through Internet.<br/>

# 2. Functional Requirements

### 1.1. Registration


* <b>1.1.1.</b> New visitor shall be able to sign-up using a valid username, password and email address<br/>
    * <b>1.1.1.1.</b> New visitor shall also be able to sign up with his social media account.<br/>
* <b>1.1.2.</b> There shall not be any payment for registration<br/>
* <b>1.1.3.</b> Non-users shall be able to search and view the concert pages including the user comments<br/>
* <b>1.1.4.</b> Non-users shall not be able comment, rate comments or view user profiles<br/>
* <b>1.1.5.</b> Users shall be able to reset their passwords by receiving an email with the reset link<br/>
* <b>1.1.6.</b> Users shall be able to login using their usernames and passwords or their emails and password<br/>
    * <b>1.1.6.1.</b> Users shall be able to login using their social media accounts.<br/>
* <b>1.1.7.</b> Users shall be able to temporarily suspend their account<br/>
    * <b>1.1.7.1.</b> Users shall provide their password if they want to suspend their account<br/>
* <b>1.1.8.</b> Users shall be able to permanently delete their account<br/>
    * <b>1.1.8.1.</b> Users shall provide their password if they want to delete their account<br/>
    * <b>1.1.8.2.</b> Users shall also confirm their intent through email<br/>

### 1.2. User Profiles

* <b>1.2.1.</b> Users shall be able to provide their personal information in their profiles including their name,
	email address, country, city, music interests, age, gender<br/>
    * <b>1.2.1.1.</b> Users shall be able to show or hide any of their personal information<br/>
* <b>1.2.2.</b> Users shall be able to provide a profile picture<br/>
    * <b>1.2.2.1.</b> Following formats shall be accepted: JPG, PNG, BMP, TIFF<br/>
    * <b>1.2.2.2.</b> If the provided profile picture exceeds 200 pixels in any dimension, it will be resized such that 
	the it doesn't exceed 200 pixels in any dimension<br/>
* <b>1.2.3.</b> Users shall be able to display the concerts they have attended or will attend in their profile<br/>
* <b>1.2.4.</b> Users shall be able to follow other users<br/>
    * <b>1.2.4.1.</b> Following other users shall be based on an approval system, in which a follow request shall be
	sent to the user to be followed (?)<br/>
    * <b>1.2.4.2.</b> Users shall receive notifications for the concerts the people they follow will attend to<br/>
* <b>1.2.5.</b> Users shall be able to save their favorite concerts to a "Favorites" list. (?)<br/>
* <b>1.2.6.</b>Users shall be able to share comments or favorite concerts to their social networking profiles such as Facebook, Twitter, Google+, etc. (?)<br/>
* <b>1.2.7.</b>Users shall be able to edit personal details including username, name, e-mail, password(?)<br/>
* <b>1.2.8.</b>Users shall be able to save past concerts to a "Concerts Diary" list.  (?)<br/>
* <b>1.2.9.</b>Users shall be able to save concerts that they will attend to a "Concerts Wishlist" list.  (?)<br/>
* <b>1.2.10.</b>Users shall be able to follow an artist or a venue to get notificated all related concerts. (?)<br/>
* <b>1.2.11.</b>Users shall be able to send messages to other users (?)<br/>
* <b>1.2.12.</b>Users shall be able to invite other users to a concert. (?)<br/>
* <b>1.2.13.</b>Users shall be able show if they are currently at a concert in their profile. (?)<br/>



### 1.3. Concert Pages

* <b>1.3.1.</b> Users shall be able to create concert pages by providing information about the performing artist, location and date; price if desired.<br/>
* <b>1.3.2.</b> The location (venue) shall be provided by Google Maps API.<br/>
* <b>1.3.3.</b> Users shall be able to provide additional information using semantic tags.<br/>
    * <b>1.3.3.1.</b> Semantic tags shall not be predefined.<br/>
* <b>1.3.4.</b> Users shall be able to mark a concert as "attended" or "will attend."<br/>
* <b>1.3.5.</b> Users shall be able to see how many people have marked the concert as "attended" or "will attend".<br/>
* <b>1.3.6.</b> The attendees shall be able to add comments to the concert pages.<br/>
* <b>1.3.7.</b> The attendees shall be able to rate other users' comments up or down.<br/>
* <b>1.3.8.</b> Comments with higher ratings shall be shown above those that have lower ratings.<br/>
* <b>1.3.9.</b> The attendees of a concert shall be able to rate the concert after the event.<br/>
* <b>1.3.10.</b> Different pages shall be able to be created for the same event.<br/>
    * <b>1.3.10.1.</b> In the last step of an event creation, duplicate event check shall be done according to the performing artist, location and date information comparison and its results shall be shown to the user.<br/>
        * <b>1.3.10.1.1.</b>	To finish the event creation, the user shall be requested to confirm that the event s/he creates is not a duplicate of the events shown on these results.<br/>
        * <b>1.3.10.1.2.</b>	Users shall be able to suggest merge of two event pages if they belong to the same concert. The crafting system shall give the most validated information about the concert.<br/>
* <b>1.3.11.</b> Users shall be able to verify, request editing the concert information and also suggest event image on the event page. <br/>
* <b>1.3.12.</b> The owners of the ill-intentioned merge or edit requests detected by user reports shall be banned by the system/administrators.<br/>
* <b>1.3.13.</b> Guests and users shall be able to view any event created.<br/>

### 1.4. Searching

* <b>1.4.1.</b> Users shall be able to search for concerts by their artists, locations, dates and other features<br/>
* <b>1.4.2.</b> Users shall be able to search for other users by their usernames, names, email addresses and other
	features<br/>
* <b>1.4.3.</b> Users shall be able to semantically search through concert in order to find concert to their liking
	without specifying definite artists, locations dates etc.<br/>
* <b>1.4.4.</b> Users shall be able to do location based search in order to find concerts<br/>
* <b>1.4.5.</b> Users shall be able to do both simple general search and filtered advanced search<br/>
    * <b>1.4.5.1.</b> Simple search shall match using tags and keywords and should work as initial search<br/>
    * <b>1.4.5.2.</b> Advanced search shall include detailed matching with filters and shall be available to use on                 results of the initial search.</br>

### 1.5. Recommendation

* <b>1.5.1.</b> Users shall have a recommendations panel in their home page which will display the recommended
	concerts for the user<br/>
    * <b>1.5.1.1.</b> The recommended concerts shall be chosen based on several criteria including: concert history,
	followed users, musical interests, favorite bands<br/>
    * <b>1.5.1.2.</b> Users shall receive semantic tag based recommendations such as the concerts that have similar 
	semantic tags to the concerts that the user has attended to in the past<br/>

## 2. Nonfunctional Requirements

### 2.1. Privacy

* <b>2.1.1.</b> Any personal information a user chooses not to share shall never be shown to any other user<br/>
* <b>2.1.2.</b> Users shall be able to determine what information to share with other users in a very detailed manner, such that every piece of information the user provides will have the option to be shared or not shared.</br>
* <b>2.1.3.</b> Users shall be reminded to review their information sharing options as soon as they register to the system.</br>

### 2.2. Portability

* <b>2.2.1.</b> The website shall support the following browsers: Firefox, Chrome, Edge, Internet Explorer,
	Safari and Opera<br/>
* <b>2.2.2.</b> The Android application shall support all Android versions higher than 4.1.0.<br/>

### 2.3. User Friendliness

* <b>2.3.1.</b> In their homepage users shall be able to see the concerts recommended for them, search for concerts,
	see the concerts the people they follow will attend
* <b>2.3.2.</b> Users shall receive no emails from the service, other than account related critical emails (account 
	activation, lost password etc.), unless they explicitly request to do so.<br/>
* <b>2.3.3.</b> Native language of the application shall be English, but users shall be able to choose between the available languages. **(?)** <br/>
    * <b>2.3.3.1.</b> Available languages shall include English and Turkish.
* <b>2.3.4.</b> There shall be a complete, unambiguous, structured user manual<br/>


### 2.4. Security and Reliability

* <b>2.4.1.</b> User passwords shall be archived in the database in a hashed and crypted manner<br/>
* <b>2.4.2.</b> An offline backup of the database shall be maintained and updated weekly<br/>
* <b>2.4.3.</b> The website and the application shall be available upon request by the users<br/>
* <b>2.4.4.</b> Updates that users make shall be available in minimum time possible<br/>
* <b>2.4.5.</b> The system shall have a low possibility of failure<br/>
* <b>2.4.6.</b> In the event of a failure, the system will be available again with no data loss under 6 hours.<br/><br/>
* <b>2.4.7.</b> When under unexpectedly large workload, malicious or not, precautions shall be taken to prevent system failure and impact user access as little as possible **(?)** <br/>
* <b>2.4.8.</b> Measures shall be taken to identify and disallow unauthorized access **(?)** <br/>