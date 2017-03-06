## Summary
## Use Case Diagram
<img src="http://i.hizliresim.com/V0VAmP.png"></a>

## Use Cases
**Use case:** Creating a concert page<br/>

**Actors:** Registered user<br/>

**Description:** User shall create a new concert page by providing certain information about it such as; artist, location and date.<br/>

**Data:** Information about the related concert<br/>

**Preconditions:** <br/>
- The user is logged in

**Normal flow of events:**<br/>
- User opens the home page
- User enters the concert creation page
- User fills the necessary information about the concert
- User fills additional information about the concert if he/she desires
- User adds semantic tags to be associated with the concert page
- User completes the concert creating procedure without a problem

**Extensions:**<br/>
- After the user completes page creation, existing concerts are compared to the new concert and if a similar concert already exists (same date, artist and location), the user is asked to verify that this is not the concert he/she is trying to create a page for.

**Post-conditions:**<br/>
- The concert page is created

----------------------------

**Use case:** Searching<br/>

**Actors:** Registered user, Non-registered user<br/>

**Description:** A user is able to search for existing concert pages by specifying their artists, locations, dates, tags or creators. A user is also able to search for registered users by specifying their user names.<br/>

**Pre-conditions:** <br/>
- None

**Normal flow of events:**<br/>
- User or guest enters the keywords he/she would like to search for into the search bar
- The system finds the concerts that match these keywords and produces a search result accordingly
- User is presented with the search results and may continue with a go to a resulting concert by clicking its entry or may make a new search if he/she is not satisfied with the results

**Extensions:**<br/>
- There may be no concerts that match the given keywords in which case the user is prompted with an advanced search form and asked to refinehis/her search queries in order to get better results

**Post-conditions:**<br/>
- Search statistics of the website is updated

----------------------------

**Use case:** Commenting

**Actors:** Registered user<br/>

**Description:** A user is able to add comments to an existing concert page<br/>

**Pre-conditions:**<br/>
- The user is properly logged-in

**Normal flow of events:**<br/>
- The user enters into a concert page
- The user enters the comment he/she desires into the comment box and sends the comment

**Post-conditions:**<br/>
- The comment section of the related concert is updated and the new comments is now visible
- The comment history of the user is updated

----------------------------

**Use case:** Registration<br/>

**Actors:** Non-registered user<br/>

**Description:** A non-registered user is able to create an account<br/>

**Pre-conditions:**<br/>
- Owning an e-mail address/social media account<br/>

**Normal flow of events:**<br/>
**1.** The non-registered user clicks the "Sign Up" button to navigate to the sign up screen.<br/>
**2a.** The non-registered user enters his/her first name, last name, email address,a username and a password.<br/>
**3.** The non-registered user accepts Concertify's terms&privacy policy.<br/>
**4.** The non-registered user completes the registration.<br/>
**5.** The login page is redirected.<br/>

**Alternative Flows**<br/>
**2b.** The non-registered user selects signing up with his/her social media account.<br/>

**Post-conditions:**<br/>
- The non-registered user becomes a registered-user<br/>

| <b>Use Case 1</b> |
|-------------------|
|<b>Actors:</b> |
|<b>Description:</b> |
|<b>Description:</b> |
|<b>Description:</b> |