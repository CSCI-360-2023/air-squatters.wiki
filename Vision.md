<ins>Purpose:</ins> The College of Charleston is requesting an application built to sell event tickets. This system will allow a user to search for events and purchase tickets.

<ins>Overview:</ins>
Implement Java app secure ticketing system for CofC events that interacts with a DB. 

# Technical Requirements

1. Must be built using the Java object-oriented language.  
2. Must include unit tests for each applicable method. 

# Requirements

1. User profile 
    - CofC email requirement 
    - Unique username
    - Secure password
        - 15 characters, upper and lower case characters, number, special character 
1. Event search 
    - Sort by date
1. Ticket purchase
    - Check availability
        - Allow users to purchase if they are available 
    - Process payment
        - Display success message if payment is successful, error if not
            - Update inventory if payment is successful
## Stretch Goals
1. Add event to Google Calendar
2. Seat selection
    - Update seat map

[UML Diagram](https://lucid.app/lucidchart/e0b127de-577b-431a-9e87-1a4cf4bf5762/edit?invitationId=inv_0db28f42-7694-4cab-ad8f-59b65a0755ab)
