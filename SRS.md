# _Software Requirements Specification_ <br/> for <br/> Real Estate Web Application


_Prepared by_ <br/> <br/>
Sakil Hasan - 1811193042 <br/>
Md. Asif Khan Rifat - 1812573042 <br/>
Sanjana Rahman Nijhu - 2012872042 <br/>
B.M. Saad Alvee - 2013044042 <br/> <br/>
North South University <br/>
CSE - 327 Software Engineering <br/>
4 March 2022 <br/>
# Revision History

| Revision | Date       | Author(s)            | Description                                                        |
|----------|------------|----------------------|--------------------------------------------------------------------|
| 1.0      | 04.03.2022 | Md. Asif Khan Rifat  | Modified User Classes and Characteristics, Functional Requirements |
| 2.0      | 06.03.2022 | Sanjana Rahman Nijhu | Modified Introduction, Product Scope                               |
| 2.0      | 06.03.2022 | B.M. Saad Alvee      | No Change                                                          |
| 2.0      | 06.03.2022 | Sakil Hasan          | No Change                                                          |

# Chapter 1 <br/>
## Introduction <br/>
Real estate web app is an application program which will help people to find property/apartment for
living purposes. Finding the perfect home can be a time consuming task. Our application will make
this tiresome work seem easy and simple. The realtors will be able to advertise properties for sale or
rent and the user can discover homes/properties of different price ranges in a matter of seconds. Best
part about our application will be that the users can fill up a criteria form where they will be able to
choose price range, apartment size, how many square feets, bedroom numbers, pictures etc and this
criteria form will help the users to find the perfect home for them in a more efficient way. They can
also send messages to the realtors for renting/buying purposes. In this way both parties will be
benefited by using this application program. This Real estate web application will work as a
connector between home seekers and house owners.
### 1.1 Purpose <br/>
The goal of this document is to provide a full description of the web application "Real
Estate"and it is to help people find the perfect home in an efficient and simple way. Our
vision is To provide viable housing solutions to every segment of our society. Both users and
realtors are going to be benefited by this application since it will work as a connector
between them. This paper tries to investigate and describe the app's purpose and features, as
well as its interfaces, goals, limitations, and how data and inputs are processed. This paper
was written with both users and administrators in mind, and it will be presented to the
faculty for approval.
### 1.2 Intended Audience
This SRS was made keeping the approving committee (faculty), fellow developers, Project
Testers, Marketing Department and application users in mind.
### 1.3 Intended Use
This SRS was created so that individuals who refer to it receive a clear instruction and
method on how the program was produced, what its important features are, and how to use
them in the most effective manner possible.

* **Developers:** <br/>
Developers can use this SRS to quickly understand what the project is about, which areas
they should focus on, which aspects they should improve, and whether new features or
functionalities should be included in any upgrade.
* **Project Testers:** <br/>
Testers can use this SRS to ensure that projects are completed according to specifications.
Because of SRS, testers will be able to quickly figure out where to look and what problem or
bug they should be looking for, making testing more structured.
* **Marketing Department:** <br/>
We will try to concentrate on the topic of SRS informing the marketing department about
our project, as well as the Commercial Management sector Sales Executive component.
Our marketing staff can simply brief our clients or users on the benefits of our project and
how they will profit from utilizing our application, ensuring that our promotional program
runs smoothly.
### 1.4 Product Scope
This Real Estate app will allow a real estate firm/company or simply any realtor to submit
real-time details on various real estate that are available for rent or sale. The location, area,
rooms, kind, photographs, price, and a general overview/description of the real estate will be
included in the details.

Users can fill up a criteria form or just search for apartments in general on our web
application. But to view the listing details(like bedroom numbers, pictures) or a general
overview of the house the user has to sign into his/her account. After signing up, an
authenticated/verified customer will be able to search through the collection of real estates
based on the parameters the person is looking for and locate the property they want to
buy/rent upon viewing the listing details and pictures.
The application's goal is to provide a method for real estate firms to advertise their real estate
collections and for the public to learn about them and find a perfect home for them through
this application.
### 1.5 References
IEEE. IEEE Std 830-1998 IEEE Recommended Practice for Software Requirements Specifications.
IEEE Computer Society, 1998.
# Chapter 2
## Overall Description
### 2.1 User Classes and Characteristics
| Tenant/ Buyer |  ● Can view lands or apartments that are up for sale or rent. <br /> ● Can choose from the listed lands. <br /> ● Will be able to contact the real estate agents. |
| :-------------|:----------------------------------------------------------------------------------------------------------------------------------|
| Admin         | ● Can advertise properties of realtors for sale or rent through this web app.                                                                   |
| System        | ● For authentication & notifications.                                                                                                           |
### 2.2 User Needs
Our web application program offers to buy and sell homes directly in dozens of markets across the
country, allowing sellers to control their timeline and users to efficiently find a home without any
hassle. Both parties can benefit from this web app since buyers will get plenty of options here from
which they can choose their favourite listings and realtors will also get to advertise their housings.
For example, if a buyer is wishing to buy a house he/she can filter out the listings according to
his/her budget and see all the possible options left for him/her. A user can also contact the agent for
further inquiry through email. Some simple words for our users- “Whether you’re buying, selling or
renting, we can help you move forward.”
### 2.3 Operating Environment
The followings define the operating environment for the “Real Estate Web App”:
1. Platform: Web Application.
2. Database: PostgreSQL.
3. Server System: Localhost.
4. Operating system: Any (since web app).
### 2.4 Constraints
For every project, there are some restrictions/risks that we need to consider in order to ensure a
project's ultimate success. Some constraints of our project are listed below:
1. For Network issues, any mobile product has to contend with network latencies and failure
   points. Planning for these earlier on, or we may find our users losing because they keep
   staring at a ‘Try again later’ or ‘Connecting…’ message. <br />
2. We have to develop the application using Python language and Django Framework. <br />
Cons of Django: <br />
* No conventions
* Doesn’t support small projects very well
* Monolithic framework
* Multiple request issue
3. We only have two months to complete the project.
### 2.5 Assumptions
The user is assumed to be familiar with the internet since the application is a web-based application.
It is also assumed that the users know English since they need to communicate through this
language. The user needs a device which is connected to the internet, that can be either a phone or a
tablet or a computer and we also assume that every of our users have an email account which is
needed to verify the actual account in this web. To register as an agent the user will be needing a
license number which is also assumed to be real all the time.
# Chapter 3
## Requirements
### 3.1 Functional Requirements
### 1. As a Buyer/Tenant
**I want to** buy an apartment or property or rent a house and that requires registering and creating a profile in the app<br>
**so that,** I can use all the features of the application and buy my desired property.

### Confirmation:
* Users or buyers must provide the following information: name, email id and password to create a profile.
* Users registration will be revoked if any of the fields are left blank or if any information seems to be invalid such as password is less than six characters, “confirm password” does not match with previously written password and if an account already exists with the same email id.
* While signing up, the application must allow tenants to authenticate themselves using their email addresses and password.
* To validate their account, users will get a confirmation email at the email address they gave before.
* Users can also log in to their accounts directly using their Google accounts.
* Users can update information on their profiles.

### 2. As an admin

**I want to** add realtors along with their name, email, photo, description, contact no, hired date e.t.c.<br>
**so that,** realtors can list their properties in the system.
### Confirmation:
* Admin has to create a superuser account with name, email and password before getting access.
* Admin has to log into the administrator server after creating that account.
* Admin can add realtors by filling up their name, email, photo, description, contact number, hired date e.t.c.
* Admin can search realtors by their names.
* Admin can edit realtor’s information.


### 3. As an admin

**I want to** list the properties of realtors including necessary information, house photos with description, rent amount, location etc.<br>
**so that,** Realtors are able to sell or rent the properties.
### Confirmation:
* Admin can add property listings of the existing realtors in the database. Admin has to select for which realtor the property is listed.
* Admin must attach the realtor's name, title of the ads, property address, city, state, zip code, description, sale type, price, no of bedrooms and bathrooms, property type, area of the property, photos and listed date.
* Admin has to click the save button after filling up all the information provided by the realtors. After that, the listing will be stored successfully in the database.
* Admin can search and filter listings by realtors' names.
* As an admin, if anyone wants to know about how much sellers have earned through our app or how many properties they have sold there will be a list that shows our top sellers and that will be decided by the number of properties an individual has sold.

### 4. As an admin

**I want to** update and remove property listings<br>
**so that,** if Realtors need to modify any information or if the property is already sold, the buyers don't need to watch those.
### Confirmation:
* Admin can update property listings by clicking on any existing listing. Admin must save it after modifying listing information to get updated.
* Admin can delete listings if Realtors sold their properties already.
* If a property is already sold there is no point to show that to the buyers, so the admin will keep updating the availability of the properties in the database.





### 5. As a Buyer/Tenant

**I want to** view all the posted ads of properties and houses from the realtors<br>
**so that,** I can choose my desired property to buy or rent.
### Confirmation: 
* Users can view and browse all property listings summary on the front page that are listed by the admin.
* Users can navigate to the next page of listings via pagination.
* Users can view details of the ads by clicking “view details” of each listing. On that page, tenants will get all the information provided by the realtors such as property address, city, state, zip code, description, sale type, price, no of bedrooms and bathrooms, property type, area of the property, photos and listed date.
* There will be written a yes or no in the availability box beside that particular property that is being viewed so that the user can know whether a property is available or already has been sold. 

### 6. As a Buyer/Tenant

**I want to** search and sort listings by city, price, bedroom numbers, square feet e.t.c.<br>
**so that,** I have the option to purchase or rent property in a selected area which fits my criteria and budget.

### Confirmation: 
* Users can select/set some boundaries by choosing the city name, price or other information from the dropdown menu of the search boxes and then click the search button.
* The system will come up with property listings that are only located in that particular city and within the price range that the user-provided.
* If there is no listing available in the given criteria, it will show “NO LISTING AVAILABLE.”
* If the user goes to the second page to see more options there will be a pop up that says “Need more options? Up your price by 5000 takas to find your perfect house”
* Users can view the selected properties in a certain region.
* Users can sort the listings according to price in ascending and descending order.
* Users can choose not to give constraints too and view all types of listings in different ranges.

### 7. As a Buyer/Tenant

**I want to** filter ads based on the criteria that I have <br>
**so that,** I can choose property maintaining my desired criteria to buy or rent.

### Confirmation: 
* Users can filter property listings based on some criteria such as sale or rent, minimum price, minimum no of bedrooms and bathrooms, property type, minimum size of the property, days listed, no of photos e.t.c.
* Users will be able to see the properties which satisfy the given conditions.
* If a buyer is confused between two properties that both meet his criteria there will be an option where he can compare two properties and then select the perfect one for him.

### 8. As a Buyer/Tenant

**I want to** communicate with realtors via mail or phone<br>
**so that,** I can get more information regarding the property and buy or rent accordingly.

### Confirmation:
* Users may contact a real estate agent by filling up the contact form.
* Users have to fill up their name, email, subject and detailed query. After that, the tenant has to submit it.
* An email will be sent to the admin’s email account along with the tenant’s given inquiry. All the inquiries along with user names and emails will be stored in the database.


### 3.2 Nonfunctional Requirement

**Performance Requirements**

* The system must be loaded within minimal response times when users will enter our
website.
* The system should be able to handle high traffic from various devices.
* The search engine will be fast and efficient.

**Scalability Requirements**

* The application is highly scalable; It can be scaled up to millions of users because it is using
the google cloud platform.

**Security Requirements**

* System will use JSON Web Token Authentication. When the user successfully logs in using
their credentials, a JSON Web Token will be returned. Since tokens are credentials, great
care must be taken to prevent security issues.
* Normal users can just read or write information but they can not edit or modify existing
information.
* Because only authenticated users can access the server, the system should be completely
secure. It should take into account the following three factors:
    * Confidentiality: The user is able to determine who has access to their information.
    * Integrity: Only account owners will be allowed to make changes to their data.
    * Availability: At all times, the application must be accessible.

**Safety Requirements**
* Since this is an online platform, we won’t have to deal with safety issues much often. But to
avoid unnecessary risks, and potential crises, rent-seekers and realtors will be able to report
the issue/problem to administrators for violating community standards.

**Maintainability Requirements**

* The system should be easily maintainable to allow for additional upgrades that can be
implemented in the future.

**Software Quality Attributes**
* Accurate and precise processes must be performed by the system to avoid problems.
* The system must be flexible. Should be easily modified.
* The execution process must be fast and responsive.
* The User Interface of the system will be user friendly.
* Ensuring portability. The software is a web-based application and is built in Python and
PostgreSQL. So it is platform-independent.

# Appendix A
## Glossary

**SRS:** A software requirements specification (SRS) is a document that explains what the software
will accomplish and how it will function. The software requirements specification puts out
functional and non-functional requirements, as well as a set of use cases that explain how the
software should interact with the user for a flawless interaction. <br />
**Tenant:** A rent seeker who usually seeks a house or flat for rent. <br />
**Realtors:** A person who acts as a real estate agent for the sale and purchase of properties such as
buildings and land.