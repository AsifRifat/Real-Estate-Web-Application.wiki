## 1. As a Buyer/Tenant
**I want to** buy an apartment or property or rent a house and that requires registering and creating a profile in the app.<br>
**So that** I can use all the features of the application and buy my desired property.

## Confirmation:
* Users or buyers must provide the following information: name, email id and password to create a profile.
* Users registration will be revoked if any of the fields are left blank or if any information seems to be invalid such as password is less than six characters, “confirm password” does not match with previously written password and if an account already exists with the same email id.
* While signing up, the application must allow tenants to authenticate themselves using their email addresses and password.
* To validate their account, users will get a confirmation email at the email address they gave before.
* Users can also log in to their accounts directly using their Google accounts.
* Users can update information on their profiles.

## 2. As an admin

**I want to** add realtors along with their name, email, photo, description, contact no, hired date e.t.c.<br>
**So that** realtors can list their properties in the system.
## Confirmation:
* Admin has to create a superuser account with name, email and password before getting access.
* Admin has to log into the administrator server after creating that account.
* Admin can add realtors by filling up their name, email, photo, description, contact number, hired date e.t.c.
* Admin can search realtors by their names.
* Admin can edit realtor’s information.


## 3. As an admin

**I want to** list the properties of realtors including necessary information, house photos with description, rent amount, location etc.<br>
**So that** Realtors are able to sell or rent the properties.
## Confirmation:
* Admin can add property listings of the existing realtors in the database. Admin has to select for which realtor the property is listed.
* Admin must attach the realtor's name, title of the ads, property address, city, state, zip code, description, sale type, price, no of bedrooms and bathrooms, property type, area of the property, photos and listed date.
* Admin has to click the save button after filling up all the information provided by the realtors. After that, the listing will be stored successfully in the database.
* Admin can search and filter listings by realtors' names.
* As an admin, if anyone wants to know about how much sellers have earned through our app or how many properties they have sold there will be a list that shows our top sellers and that will be decided by the number of properties an individual has sold.

## 4. As an admin

**I want to** update and remove property listings<br>
**So that** if Realtors need to modify any information or if the property is already sold, the buyers don't need to watch those.
## Confirmation: 
* Admin can update property listings by clicking on any existing listing. Admin must save it after modifying listing information to get updated.
* Admin can delete listings if Realtors sold their properties already.
* If a property is already sold there is no point to show that to the buyers, so the admin will keep updating the availability of the properties in the database.





## 5. As a Buyer/Tenant

**I want to** view all the posted ads of properties and houses from the realtors<br>
**So that** I can choose my desired property to buy or rent.
## Confirmation: 
* Users can view and browse all property listings summary on the front page that are listed by the admin.
* Users can navigate to the next page of listings via pagination.
* Users can view details of the ads by clicking “view details” of each listing. On that page, tenants will get all the information provided by the realtors such as property address, city, state, zip code, description, sale type, price, no of bedrooms and bathrooms, property type, area of the property, photos and listed date.
* There will be written a yes or no in the availability box beside that particular property that is being viewed so that the user can know whether a property is available or already has been sold. 

## 6. As a Buyer/Tenant

**I want to** search and sort listings by city, price, bedroom numbers, square feet etc.<br>
**So that** I have the option to purchase or rent property in a selected area which fits my criteria and budget.

## Confirmation: 
* Users can select/set some boundaries by choosing the city name, price or other information from the dropdown menu of the search boxes and then click the search button.
* The system will come up with property listings that are only located in that particular city and within the price range that the user provided.
* If there is no listing available in the given criteria, it will show “NO LISTING AVAILABLE.”
* If the user goes to the second page to see  more options there will be a pop up which says “Need more options? Up your price by 5000 taka to find your perfect house ”
* Users can view the selected properties in a certain region.
* Users can sort the listings according to price in ascending and descending order.
* Users can choose not to give constraints too and view all types of listings in different ranges.

## 7. As a Buyer/Tenant

**I want to** filter ads based on the criteria that I have. <br>
**So that** I can choose property maintaining my desired criteria to buy or rent .

## Confirmation: 
* Users can filter property listings based on some criteria such as sale or rent, minimum price, minimum no of bedrooms and bathrooms, property type, minimum size of the property, days listed, no of photos e.t.c.
* Users will be able to see the properties which satisfy the given conditions.
* If a buyer is confused between two properties which both meet his criterias there will be an option where he can compare two properties and then select the perfect one for him.

## 8. As a Buyer/Tenant

**I want to** communicate with realtors via mail or phone.<br>
**So that** I can get more information regarding the property and buy or rent accordingly.

## Confirmation:
* Users may contact a real estate agent by filling up the contact form.
* Users have to fill up their name, email, subject and detailed query. After that, the tenant has to submit it.
* An email will be sent to the admin’s email account along with the tenant’s given inquiry. All the inquiries along with user names and emails will be stored in the database.
