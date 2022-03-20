Title: Check Listing Ads Online
Actor: User
Scenario:
User has to go to the Real Estate App’s Homepage where he/she will find a form where he/she can choose Sale, Price, Bedrooms, HomeTypes, Baths, SQFT, DaysListed, Photos depending on his/her choices. They can also keep the dropdown boxes blank. After choosing he/she has to click the save button.
If the user keeps all the dropdown boxes blank then the app will show all the listing ads.
If the user fills out at least one box then the web app will show filtered listing ads depending on his/her choices of the dropdown boxes.
Exception:
Too many server requests is not controllable for the server.
Too many users at the same time can cause server traffic.
User Input error.
Precondition:
Users can read and write English.
Users have devices that support internet service.
Users are familiar with the website environment.
Users have a stable internet connection.
Users are familiar with web browsing and can interact with websites.
Post condition:
Successful: User can see the listing ads.
Unsuccessful: User is unable to see the listing ads.Therefore, it shows an error message and asks to try again.
Exception : Stay on the same page if possible.
 


Title: Sign Up
Actor: User
Scenario:
To gain access to the details of the listings, the User has to create an account. 
The user will have to provide information about his/herself to sign up. The portal will ask the user to give her first name, last name, phone number, address, email, and lastly a password to create a secured account. By creating an account, the user will gain access to the portal and can use all of its functionalities.
Exception:
Too many server requests is not controllable for the server.
The webpage may not load due to a weak internet connection.
User Input error(e.g. numbers instead of characters when typing name).
Precondition:
Users know how to read and write English.
Users are familiar with the website environment.
Users know how to submit the signup request.
Users have a stable internet connection.
Users are familiar with web browsing and can interact with the website.
Postcondition:
Successful: The user will see “sign up complete” text.
Unsuccessful: The user is unable to sign up and it will return to the homepage.
Exception : The portal stays on the same page if possible
 
 
 
Title: Log In
Actor: User
Scenario:
To gain access to the site, the User has to login with the account they created in the portal. 
The user will have to provide information about his/her portal account. The portal will ask the user to give his/her account details(email and phone number) for account verification. 
After verification, the user will gain access to the portal and can use all of its functionalities.
Exception:
Too many server requests are not controllable for the server.
The webpage may not load due to a weak internet connection. The webpage stops functioning.
User Input error(e.g. numbers instead of characters when typing email address).
Precondition:
Users are familiar with the website environment.
Users know how to submit the login details.
Users have a stable internet connection.
Users are familiar with web browsing and can interact with the website.
Users know how to read and write English.
Postcondition:
Successful: The user can successfully login to the portal.
Unsuccessful: The user is unable to log in and it will return to the homepage.
Exception: The portal stays on the same page if possible
 
 
Title: View listing details
Actor: User
Scenario:
To use this function, the user must have an account created and logged into the portal. 
The User can fill up the form to his/her likings and view filtered listing ads. User can click on the ads he/she likes and see photos, details of the real estate and can send an email to the owner/agent of the real estate if he/she is interested.
Exception:
Too many server requests are not controllable for the server.
The webpage may not load due to a weak internet connection. The webpage stops functioning.
User Input error(e.g. numbers instead of characters when searching locations.
Precondition:
Users know how to read and write English.
Users are familiar with the website environment.
Users know how to search.
Users have a stable internet connection.
Users are familiar with web browsing and can interact with the website.
Postcondition:
Successful: The user can successfully search for real estate and view details of it.
Unsuccessful: The webpage stops functioning.Hence, shows error message
Exception: The portal stays on the same page if possible
 
 
 
Title: Post Real Estate for Sell/ Rent
Actor: User(Agent)
Scenario:
After logging in to the system, the agent can post his/her apartment details,upload pictures and update bio.
She/he will see a text “Want to sell/rent your apartment?Click here!”and under the message, there will be a post option. After clicking on a post, the agent will see two options called ‘ Post for Selling Apartment’ and ‘Post for renting Apartment’. They can write the apartment details accordingly and post for users to view.
Exception:
If the user(Agent) keeps any option blank.
The page may not work due to poor internet connection
Precondition:
User must be logged in as an agent.
They must have a strong internet connection.
Agents must know how to read and write English.
Postcondition:
Successful: Posted successfully
Unsuccessful: Shows error message or stays on the same page.
Exception: The portal stays on the same page if possible.
 
 
 
 
Title: Update Post 
Actor: User(Agent)
Scenario:
After logging in to the system, the agent can update their post (his/her apartment details,upload pictures and bio).
She/he will have to click the update option to update any details.
Exception:
If the user(Agent) keeps any option blank after updation.
The page may not work due to poor internet connection
Precondition:
User must be logged in as an agent.
They must have a strong internet connection.
Agents must know how to read and write English.
Agents should be able to operate changes while updating
Postcondition:
Successful: Updated successfully
Unsuccessful: Shows error message or stays on the same page.
Exception: The portal stays on the same page if possible.
 
 
 
 

Title: Contact Agent
Actor: User
Scenario:
After logging in to the system, the user can view different agents' posts about his/her apartment details. 
The apartment seeker will see an option contact form with apartment details. If they want to contact the agent, they can fill up the form, and the agent will get a notification through email.
Exception:
If the user keeps any option blank
The page may not work due to poor internet connection
Precondition:
The user must be logged in 
User must have a strong internet connection
Users know how to read and write English.
Users are familiar with the website environment.
Postcondition:
Successful: shows text “Email sent successfully”
Unsuccessful: shows error text
Exception: The portal stays on the same page if possible


 
 
 
 
Title: Confirm Booking
Actor: User
Scenario:
After viewing listings users can decide to confirm the booking of the real estate. For this, they have to click the book button under the listing ad. There they have to fill out the information(name, email, contact number) and click on the contact booking option below.
After clicking on the confirm booking option, the user will see a text message “”Booking confirmed” and the agent of the real estate will receive a notification through email .
Exception:
The webpage may not load due to a weak internet connection.
If the user keeps any option blank while booking(name, email, contact number)
User Input error(e.g. numbers instead of characters when typing name).
Precondition:
Users are logged in.
Chosen apartment should be available.
Users have a stable internet connection.
Users are familiar with web browsing and can interact with the website.
Users know how to read and write English.
Postcondition:
Successful: The user can successfully confirm their booking.
Unsuccessful: It will show a text “Already Booked” or if it’s a network issue then it will show an error message.
Exception : The portal stays on the same page if possible


 
