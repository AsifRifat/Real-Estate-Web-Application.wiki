# Title: Check Listing Ads Online
## Actor: User
# Scenario:
* User has to go to the Real Estate App’s Homepage where he/she will find a form where he/she can choose Sale, Price, Bedrooms, HomeTypes, Baths, SQFT, DaysListed, Photos depending on his/her choices. They can also keep the dropdown boxes blank. After choosing he/she has to click the save button.<br>
* If the user keeps all the dropdown boxes blank then the app will show all the listing ads.<br>
* If the user fills out at least one box then the web app will show filtered listing ads depending on his/her choices of the dropdown boxes.<br>
## Exception:<br>
* Too many server requests is not controllable for the server.<br>
* Too many users at the same time can cause server traffic.<br>
User Input error.<br>
## Precondition:<br>
* Users can read and write English.<br>
* Users have devices that support internet service.<br>
* Users are familiar with the website environment.<br>
* Users have a stable internet connection.<br>
* Users are familiar with web browsing and can interact with websites.<br>
## Post condition:<br>
**Successful:** User can see the listing ads.<br>
**Unsuccessful:** User is unable to see the listing ads.Therefore, it shows an error message and asks to try again.<br>
**Exception :** Stay on the same page if possible.<br>
 


# Title: Sign Up
## Actor: User<br>
## Scenario:
* To gain access to the details of the listings, the User has to create an account. <br>
* The user will have to provide information about his/herself to sign up. The portal will ask the user to give her first name, last name, phone number, address, email, and lastly a password to create a secured account. By creating an account, the user will gain access to the portal and can use all of its functionalities.<br>
## Exception:
* Too many server requests is not controllable for the server.<br>
* The webpage may not load due to a weak internet connection.<br>
* User Input error(e.g. numbers instead of characters when typing name).<br>
## Precondition:<br>
* Users know how to read and write English.<br>
* Users are familiar with the website environment.<br>
* Users know how to submit the signup request.<br>
* Users have a stable internet connection.<br>
* Users are familiar with web browsing and can interact with the website.<br>
## Postcondition:<br>
**Successful:** The user will see “sign up complete” text.<br>
**Unsuccessful:** The user is unable to sign up and it will return to the homepage.<br>
**Exception:** The portal stays on the same page if possible.<br>
 
 
 
# Title: Log In
## Actor: User
## Scenario:
* To gain access to the site, the User has to login with the account they created in the portal. <br>
* The user will have to provide information about his/her portal account. The portal will ask the user to give his/her account details(email and phone number) for account verification. <br>
* After verification, the user will gain access to the portal and can use all of its functionalities.<br>
## Exception:
* Too many server requests are not controllable for the server.<br>
* The webpage may not load due to a weak internet connection. The webpage stops functioning.<br>
* User Input error(e.g. numbers instead of characters when typing email address).
## Precondition:<br>
* Users are familiar with the website environment.<br>
* Users know how to submit the login details.<br>
* Users have a stable internet connection.<br>
* Users are familiar with web browsing and can interact with the website.<br>
* Users know how to read and write English.<br>
## Postcondition:
**Successful:** The user can successfully login to the portal.<br>
**Unsuccessful:** The user is unable to log in and it will return to the homepage.<br>
**Exception:** The portal stays on the same page if possible.<br>
 
 
# Title: View listing details
## Actor: User
## Scenario:
* To use this function, the user must have an account created and logged into the portal. <br>
* The User can fill up the form to his/her likings and view filtered listing ads. User can click on the ads he/she likes and see photos, details of the real estate and can send an email to the owner/agent of the real estate if he/she is interested.<br>
## Exception:<br>
* Too many server requests are not controllable for the server.<br>
* The webpage may not load due to a weak internet connection. The webpage stops functioning.<br>
* User Input error(e.g. numbers instead of characters when searching locations.<br>
## Precondition:
* Users know how to read and write English.<br>
* Users are familiar with the website environment.<br>
* Users know how to search.<br>
* Users have a stable internet connection.<br>
* Users are familiar with web browsing and can interact with the website.<br>
## Postcondition:
 **Successful:** The user can successfully search for real estate and view details of it.<br>
**Unsuccessful:** The webpage stops functioning.Hence, shows error message.<br>
**Exception:** The portal stays on the same page if possible.<br>
 
 
 
# Title: Post Real Estate for Sell/ Rent
## Actor: User(Agent)
## Scenario:
* After logging in to the system, the agent can post his/her apartment details,upload pictures and update bio.<br>
* She/he will see a text “Want to sell/rent your apartment?Click here!”and under the message, there will be a post option. After clicking on a post, the agent will see two options called ‘ Post for Selling Apartment’ and ‘Post for renting Apartment’. They can write the apartment details accordingly and post for users to view.<br>
## Exception:<br>
* If the user(Agent) keeps any option blank.<br>
* The page may not work due to poor internet connection.<br>
## Precondition:<br>
* User must be logged in as an agent.<br>
* They must have a strong internet connection.<br>
* Agents must know how to read and write English.<br>
## Postcondition:
**Successful:** Posted successfully.<br>
**Unsuccessful:** Shows error message or stays on the same page.<br>
**Exception:** The portal stays on the same page if possible.<br>
 
 
 
 
# Title: Update Post 
## Actor: User(Agent)
## Scenario:
* After logging in to the system, the agent can update their post (his/her apartment details,upload pictures and bio).<br>
* She/he will have to click the update option to update any details.<br>
## Exception:
* If the user(Agent) keeps any option blank after updation.<br>
* The page may not work due to poor internet connection.<br>
## Precondition:
* User must be logged in as an agent.<br>
* They must have a strong internet connection.<br>
* Agents must know how to read and write English.<br>
* Agents should be able to operate changes while updating.<br>
## Postcondition:
**Successful:** Updated successfully.<br>
**Unsuccessful:** Shows error message or stays on the same page.<br>
**Exception:** The portal stays on the same page if possible.<br>
 
 
 
 

# Title: Contact Agent
## Actor: User
## Scenario:
* After logging in to the system, the user can view different agents' posts about his/her apartment details. <br>
* The apartment seeker will see an option contact form with apartment details. If they want to contact the agent, they can fill up the form, and the agent will get a notification through email.<br>
## Exception:
* If the user keeps any option blank<br>
* The page may not work due to poor internet connection<br>
## Precondition:
* The user must be logged in.<br> 
* User must have a strong internet connection.<br>
* Users know how to read and write English.<br>
* Users are familiar with the website environment.<br>
## Postcondition:
**Successful:** shows text “Email sent successfully”<br>
**Unsuccessful:** shows error text. <br>
**Exception:** The portal stays on the same page if possible. <br>


 
 
 
 
# Title: Confirm Booking
## Actor: User
## Scenario:
* After viewing listings users can decide to confirm the booking of the real estate. For this, they have to click the book button under the listing ad. There they have to fill out the information(name, email, contact number) and click on the contact booking option below.<br>
* After clicking on the confirm booking option, the user will see a text message “”Booking confirmed” and the agent of the real estate will receive a notification through email .<br>
## Exception:
* The webpage may not load due to a weak internet connection.<br>
* If the user keeps any option blank while booking(name, email, contact number).<br>
* User Input error(e.g. numbers instead of characters when typing name).<br>
## Precondition:
* Users are logged in.<br>
* Chosen apartment should be available.<br>
* Users have a stable internet connection.<br>
* Users are familiar with web browsing and can interact with the website.<br>
* Users know how to read and write English.<br>
## Postcondition:
**Successful:** The user can successfully confirm their booking.<br>
**Unsuccessful:** It will show a text “Already Booked” or if it’s a network issue then it will show an error message.<br>
**Exception :** The portal stays on the same page if possible.<br>


 
