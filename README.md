Objective: 
To develop an application that uses database to manage data.

Abstract:
HotelHaven is a mobile application designed to streamline the hotel booking process. Through Flutter-flow for frontend and Firebase for backend, it provides users with a convenient platform to search for hotels, make bookings, manage their profiles, and ensure secure transactions. This report outlines the system's features, database schema, SQL commands, UI design, and functional code snippets.

Problem Statement:

HotelHaven aims to address the following requirements:

1)Data Requirements:
•	Store user profiles securely.
•	Maintain a database of hotels with essential details like name, location, price, and ratings.
•	Record booking details for each transaction.

2)Functional Requirements:
•	User authentication for sign-up and login.
•	Display all available hotels upon login.
•	Enable users to search for hotels based on location.
•	Allow users to book hotels and confirm payments securely.
•	Provide functionality for users to view and manage their profiles.



ER Diagram:

<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/0462c08f-1d75-43ce-aee9-2c2c0cc348e7" />

 

Relational Tables:

CUSTOMER:
•	U-ID (Primary Key)
•	NAME
•	ADDRESS
•	CURRENT_LOCATION
•	PHONE_NO (Unique)
•	EMAIL (Unique)
•	CREATED_TIME

HOTELS:
•	HOTEL_ID (Primary Key)
•	HOTEL_NAME
•	ADDRESS
•	LOCATION
•	CONTACT_NO (Unique)
•	PRICE
•	RATINGS
•	DESCRIPTION

BOOKING_DETAILS:
•	CUS_EMAIL (Foreign Key referencing CUSTOMER)
•	HOTEL_ID (Foreign Key referencing HOTELS)
•	HOTEL_NAME (Foreign Key referencing HOTELS)
•	PRICE (Foreign Key referencing HOTELS)
•	U-ID (Foreign Key referencing CUSTOMER)

1.	Sign Up / Log In
o	Relationship between Customer and the system (implicit in the system design).
2.	View / Edit Profile
o	Relationship: Customer can update profile information.
o	Participation: Total (every customer should be able to view/edit their profile).
3.	View Hotels
o	Relationship: Customer can view Hotel.
o	Participation: Total (every customer should be able to view hotels).
4.	Book Hotel
o	Relationship: Customer books Hotel.
o	Attributes: Booking_Details has CUS_EMAIL, HOTEL_ID, HOTEL_NAME, PRICE.
o	Participation: Partial (not all customers will necessarily book a hotel).
Cardinality Constraints:
•	Customer to Booking_Details: 
o	A customer can make multiple bookings.
o	Customer: Partial Participation (not every customer needs to have a booking)
o	Booking_Details: Total Participation (Every booking entry must be associated with at least one customer)
o	One-to-Many Relationship.

•	Hotels to Booking_Details: 
o	A hotel can have multiple bookings.
o	Hotel: Partial Participation – not every hotel needs to have a booking
o	Booking_Details : Total Participation – every booking detail entry must be associated with a hotel
o	One-to-Many Relationship.

•	Booking_Details to Hotel:
o	A booking detail entry is for one hotel.
o	Booking_Details: Total Participation - Every booking detail entry must be associated with a hotel
o	Hotel: Partial Participation – not every hotel needs to have a booking 
o	Many-to-One relationship.
•	Each Booking_Details entry corresponds to one Customer and one Hotel.
• Entities: 
Customer, Booking_Details, and Hotel
• Relationships:
•	User_details_booked (between Customer and Booking_Details)
•	Hotel_booked (between Booking_Details and Hotel)

• Strong Entities: Customer, Hotel
• Weak Entity: Booking_Details (dependent on Customer and Hotel)
• Primary Keys: Customer(U_ID), Hotel(Hotel_ID)
• Foreign Keys: Booking_Details(CUS_EMAIL) references Customer(Email), Booking_Details(HOTEL_ID) references Hotel(Hotel_ID)



Brief Description:

 
<img width="568" height="650" alt="image" src="https://github.com/user-attachments/assets/9c8de959-f93a-42e2-abb5-0f6c1fc770ae" />

When the user opens our app,The user will be prompted to either sign up or log in if he has previously registered an account when he opens our app. 

 <img width="531" height="994" alt="image" src="https://github.com/user-attachments/assets/bb2bf4cf-35b2-417e-9bd6-a57462aca3e1" />

The user will be asked to provide the information to establish a new account when he clicks the signup button. 

  
<img width="433" height="881" alt="image" src="https://github.com/user-attachments/assets/43a5ee5d-77f8-456f-b8cf-31a502198743" />
<img width="453" height="878" alt="image" src="https://github.com/user-attachments/assets/049211c4-3137-4381-bbc4-bcf41b42f085" />

Once the user logs in, all hotels will be shown.

 <img width="451" height="803" alt="image" src="https://github.com/user-attachments/assets/5e07fa32-f921-4cf5-aa24-e3ec50058546" />


The profile icon allows the user to view his login credentials which is stored in the firebase database, allowing him to even edit his profile info and also allows user to delete his account if the user needs to .



<img width="855" height="384" alt="image" src="https://github.com/user-attachments/assets/2497bbeb-b6db-464e-b48f-2f1cd08877c7" />


 

One additional advantage is that when a user logs in using our app, the firebase database stores all of their login information in the firebase database except for the users password ensuring the users security and privacy . 

 <img width="413" height="900" alt="image" src="https://github.com/user-attachments/assets/fe4bd7ed-79fa-460a-b14a-da7068371f6a" />

The search bar displays the type hotels you are looking for based on the location the user search’s for.
 <img width="405" height="918" alt="image" src="https://github.com/user-attachments/assets/715208b9-0f52-4659-9c2c-8cc1c0ea9ebb" />

The user can then select his desired hotel that he likes and click on the book now option.

<img width="411" height="891" alt="image" src="https://github.com/user-attachments/assets/b841f90f-38c3-4df9-a007-af41f919085f" />


 
The user will be prompted to confirm his credentials and the confirm his payment 

 <img width="409" height="898" alt="image" src="https://github.com/user-attachments/assets/7b9cbcec-56bf-482e-89dc-30292e87afc3" />

An confirmation screen will pop-up with regards to the payment and confirming the users payment was successful or not.

Firebase:

Hotel details:
 

 <img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/fd0e4ce6-0ffc-4ac2-987b-f201e03dc139" />

 <img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/5eb63de4-01d2-4fb4-bf3a-2d981de7d73b" />

 

 <img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/1ee8a03e-86d4-4156-a987-cc1ed5c88c2c" />


 <img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/3bd1563c-7076-4642-9722-0c57c685222f" />


<img width="940" height="438" alt="image" src="https://github.com/user-attachments/assets/96f55cb9-6f30-4103-9f6b-b5454f3723db" />


 <img width="940" height="452" alt="image" src="https://github.com/user-attachments/assets/18a594ef-dcfd-44ca-901a-d3fc409e4bf3" />

 

 <img width="940" height="416" alt="image" src="https://github.com/user-attachments/assets/e3670877-b69e-4111-9653-ccd0500137d9" />


 


 

 
 
 

 

Unique Features:

a) Secure Profile Storage:
HotelHaven uses Firebase to securely store user login information, including UserId, Name, Address, and ContactDetails, but not the password. This improves users' privacy and security.

b) Dynamic Payment Confirmation:
HotelHaven’s uses a dynamic payment confirmation system in place of a static confirmation procedure, giving users real-time updates on the progress of their payments. By instantly confirming successful payments, this boosts user confidence and ensures transparency and trust in the booking system.

c) Real time Synchronization:
HotelHaven uses Firebase's real-time database to keep information updated instantly across all devices. When new hotels are listed or user profiles are updated, the changes are immediately visible without manual refreshes. This ensures users always have access to the latest data. 

REFERENCES:

1. Silberschatz, Korth, Sudarshan, “Database System Concepts”, McGrawHill, 6th Edition. 
2. http://www.learndb.com/databases
3. Introduction | FlutterFlow Docs
4. Firebase Documentation (google.com)


CONCLUSION:
In conclusion, HotelHaven's dependable features and user-friendly layout make reserving hotels easier. The app guarantees safe profile management and real-time data updates through the use of Firebase and Flutter. In addition to managing their accounts and finding and booking hotels fast, users may also obtain instant payment confirmations. HotelHaven is an excellent resource for all of your lodging requirements as it offers a simple and safe booking process.

# Hotel-Haven-
