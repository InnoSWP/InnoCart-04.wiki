# The first meeting 29.05.2022
## Plans for the next week
The main goal for the first week is to make MVP (minimum viable product) that is mobile application for connecting Innopolis citizens who want to buy something in Kazan and Innopolis citizens who can deliver this stuff.

## Functionality of MVP
- Stages of delivering
  1. order is open 
  2. deliveryman accepts the order
  3. customer choose the deliveryman for deliver
  4. deliveryman delivers
  5. customer obtains product from deliveryman
  6. customer and deliveryman set a rating to each other
- UI for customers and for deliverymen
  - Customer
    - Ability to add an order of delivering (specifies the photo of product, description and address)
    - Ability to view list of deliverymen who want to perform the order
    - Ability to choose the deliverymen from the list
    - Ability to see the profile of deliveryman before choosing him
      (pictures, name, rating)
    - Ability to see the profile of deliveryman after choosing him
      (phone number, name, email)
  - Deliveryman
    - Ability to view the list of available orders
    - Ability to accept the order


## Additional functionality for further implementation
- Payment system
- Chat system
- Localisation
- Limits of delivering
- Filter of products by weight, type

## The github repo should contain MIT license 

# The second meeting 03.06.2022
[Figma project](https://www.figma.com/file/uNcYX3G4SNXs85SRhC1si3/InnoCart-UI)
## Personal information
First, we have to defend personal information. Exactly, users should have access to the personal information of a customer or an angel only during the delivery.
## Payment
- While creating the order, customer should set the price of the product and a fee that angel will earn.
- When customer choose the angel from the list of angels who want to deliver an order, customer have to pay the price of the product and the fee to the system (by now system will contain the money)
- When angel found himself in the shop, he can request money from the customer if price of the product higher that was left by customer
  - If customer reject such a request, angel get 50% of fee and the orders finishes