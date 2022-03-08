### 1. As a tenant/user

I want to register and create a profile
So that I can use all the features of the application.

## Confirmation:
Tenants must provide the following information: name, email id and password to create a profile.
Tenant's registration will be revoked if any of the fields are left blank or if any information seems to be invalid such as password is less than six characters, “confirm password” does not match with previously written password and if an account already exists with the same email id.
While signing up, the application must allow tenants to authenticate themselves using their email addresses and password.
To validate their account, users will get a confirmation email at the email address they gave before.
Tenants can also log in to their accounts directly using their Google accounts.
Tenants can update information on their profiles.

### 2. As an admin

I want to add realtors along with their name, email, photo, description, contact no, hired date e.t.c.
So that realtors can list their properties in the system.
## Confirmation:
Admin has to create a superuser account with name, email and password before getting access.
Admin has to log into the administrator server after creating that account.
Admin can add realtors by filling up their name, email, photo, description, contact number, hired date e.t.c.
Admin can search realtors by their names.
Admin can edit realtor’s information.




### 3. As an admin

I want to list the properties of realtors including necessary information, house photos with description, rent amount, location etc.
So that Realtors are able to sell or rent the properties.
Confirmation:
Admin can add property listings of the existing realtors in the database. Admin has to select for which realtor the property is listed.
Admin must attach the realtor's name, title of the ads, property address, city, state, zip code, description, sale type, price, no of bedrooms and bathrooms, property type, area of the property, photos and listed date.
Admin has to click the save button after filling up all the information provided by the realtors. After that, the listing will be stored successfully in the database.
Admin can search and filter listings by realtors' names.

## 4. As an admin

I can update and remove property listings
So that if Realtors need to modify any information or if the property is already sold.
Confirmation: 
Admin can update property listings by clicking on any existing listing. Admin must save it after modifying listing information to get updated.
Admin can delete listings if Realtors sold their properties already.

### 5. As a tenant

I want to view all posted ads
So that I can choose to buy or rent my desired property.
## Confirmation: 
Tenants can view and browse all property listings summary on the front page that are listed by the admin.
Tenants can navigate to the next page of listings via pagination.
Tenants can view details of the ads by clicking “view details” of each listing. On that page, tenants will get all the information provided by the realtors such as property address, city, state, zip code, description, sale type, price, no of bedrooms and bathrooms, property type, area of the property, photos and listed date.








### 6. As a tenant

I want to search and sort listings by city and price
So that I have the option to purchase or rent property in a selected area within my budget.

## Confirmation: 
Tenants would like to insert the city name in the search box and then click the search button.
The system will come up with property listings that are only located in that particular city.
Tenants can view the selected properties in a certain region.
Tenants may also sort the listings according to price in ascending and descending order.

### 7. As a tenant

I'd like to filter ads
So that I can choose to buy or rent property maintaining desired criteria.

## Confirmation: 
Tenants can filter property listings based on some criteria such as sale or rent, minimum price, minimum no of bedrooms and bathrooms, property type, minimum size of the property, days listed, no of photos e.t.c.
Tenants will be able to see the properties which satisfy the given conditions.

### 8. As a tenant

I want to communicate with realtors
So that I can get more information about the property and buy or rent accordingly.

## Confirmation:
Tenants may contact a real estate agent by filling up the contact form.
Tenant has to fill up his name, email, subject and detailed query. After that, the tenant has to submit it.
An email will be sent to the admin’s email account along with the tenant’s given inquiry. All the inquiries along with tenant names and emails will be stored in the database.
