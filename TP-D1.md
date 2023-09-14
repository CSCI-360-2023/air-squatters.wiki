# Secure Ticketing System Use Case Document

## Purpose

The College of Charleston wants a ticketing system which can be used to organize the sale of event tickets, allowing users to find events and purchase tickets for them.

## Use Case Specification

| Use Case Section           | Comment                                                                                                                                 |
| -------------------------- | ---------------------------                                                                                                             |
| Use Case Name              | Purchase Ticket                                                                                                                         |
| Scope                      | Secure Ticketing System                                                                                                                 |
| Level                      | User Goal                                                                                                                               |
| Primary Actor              | User                                                                                                                                    |
| Stakeholders and Interests | User: Wants to purchase ticket(s) <br> College of Charleston: Wants to sell tickets                                                     |
| Preconditions              | User has logged in, and the requested number of tickets is available                                                      |
| Success Guarantee          | The requested number of tickets is purchased (specific seat, if we get there). Inventory is updated. Payment is processed. |
| Main Success Scenario      | User purchases a ticket and the ticket (specific seat, if we get there) is removed from inventory (or marked as unavailable).                |

| Use Case Section           | Comment                                                                                                                                 |
| -------------------------- | ---------------------------                                       |
| Use Case Name              | Search for events                                                 |
| Scope                      | Secure Ticketing System                                           |
| Level                      | User goal                                                         |
| Primary Actor              | User                                                              |
| Stakeholders and Interests | User: Wants to search for events based on user specified criteria |
| Preconditions              | User has logged in, and has entered valid parameter in the search |
| Success Guarantee          | User must have entered valid parameters                           |
| Main Success Scenario      | User enters parameters and matching events are displayed          |

***

# Glossary

***

| Term                       | Definition                                              | Format                   | Validation Rules    | Aliases       |                                                                                        |
| -------------------------- | ---------------------------                             | ------------------------ | ------------------- | ------------- |
| Ticket                     | An item that allows access to an event                  |                          |                     |               |
