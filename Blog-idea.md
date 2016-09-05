## Requirement

Here are the requirements for the object model:

 - Person superclass (Name, email, password)
 - Admin is a person, who is tagged by another admin (is_admin = true)
 - Employee is a person, who is tagged manually by admin (is_employee = true)
 - Client is a separate entity that is created when "Person" places an Order.
 - Client can represent a company and can have multiple "Persons" associated. One of those is "contact_person".
 - Client can place multiple orders. Person can also create several Client records. Any person associated with Client may have access to associated orders.

## Use case scenario

When a new user registers with the portal, new "Person" entry is created. By default he is not admin nor employee. Person can then log in again anytime he needs. 

When person wants to go ahead and place a new order, this creates a new "Client" record for him, unless he already has one, in which case the existing record is used. The client record has some mandatory fields but those are not enforced until checkout takes place.

Additionally, new Order is placed, with the status "in-progress". Any parson that is associated with the "Client" can see order while it is in progress and modify it.

When new Client is created, then Person who created it will automatically be linked through "contact_person_id". Any person who is allowed to access client data is related through intermediate "client_person" table. 

##




----------------------

person is super-type of client and employee
person becomes client when it have order
one person can be client and employee at the same time - not sure about this yet
what is contact in this case? maybe it's just a person model + joined contact_info table (phone, email + address)?
client can have multiple contact-persons, probably should be able to set one contact person as primary for this client (in scope of particular order).
client (mostly juridical person, but can be physical person) can have one authorized person (physical person), but this is in scope of particular order. In another order client can have another authorised person.
maybe at some point i'll need to be able to register some kind of contacts like in CRM for leads/opportunities. Maybe only thing I know about this contact is his e-mail address if this lead is received by e-mail ... That's for a future, but have to keep this in mind while creating these models now.
