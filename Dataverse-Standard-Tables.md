In Microsoft Dataverse, tables (formerly called entities) are structured data objects that store information, similar to how tables work in a database. The standard Dataverse tables are predefined tables that come out-of-the-box with the Dataverse environment and are used for common business scenarios. Here’s an outline of some key standard Dataverse tables, including their descriptions and relationships with other tables:

#1. Account
Description: Stores information about companies with which your organization has a relationship. This could be customers, vendors, or partners.
Links to Other Tables:
Contact: Links to contacts (via primarycontactid or custom relationships).
Opportunity: Links to opportunities related to the account.
Case: Links to cases associated with the account.
Account: Can link to other accounts as parent-child relationships (via parentaccountid).
#2. Contact
Description: Stores information about individuals with whom your organization has a relationship, such as customers or employees of a company.
Links to Other Tables:
Account: Links to accounts (via parentcustomerid or accountid).
Opportunity: Links to opportunities associated with the contact.
Case: Links to cases related to the contact.
Lead: Links to the lead from which the contact was converted.
#3. Opportunity
Description: Represents potential sales or deals that your organization is working on.
Links to Other Tables:
Account: Links to the account related to the opportunity (via customerid).
Contact: Links to the contact related to the opportunity (via customerid).
Lead: Can be related to the lead from which the opportunity originated.
Quote, Order, Invoice: Links to these tables as part of the sales process.
#4. Lead
Description: Stores information about potential customers or opportunities that are yet to be qualified.
Links to Other Tables:
Account: May be associated with an account upon qualification.
Contact: May link to a contact upon qualification.
Opportunity: Often converted into an opportunity if qualified.
#5. Case
Description: Tracks customer service issues, requests, or inquiries.
Links to Other Tables:
Account: Links to the account that the case is related to.
Contact: Links to the contact that the case is related to.
Product: May link to a product if the case is related to a specific item.
Activity: Links to activities such as emails, phone calls, or tasks associated with the case.
6. Product
Description: Represents goods or services your organization sells or provides.
Links to Other Tables:
Opportunity: Links to opportunities where the product is being considered for sale.
Quote, Order, Invoice: Links to these tables as part of the sales cycle.
#7. Quote
Description: Represents a formal offer for products or services based on a specific price.
Links to Other Tables:
Opportunity: Links to the opportunity from which the quote was generated.
Order: Links to an order if the quote is accepted.
Product: Links to products included in the quote.
#8. Order
Description: Represents a request for products or services based on an accepted quote.
Links to Other Tables:
Quote: Links to the quote from which the order was generated.
Invoice: Links to an invoice generated from the order.
Product: Links to products included in the order.
#9. Invoice
Description: Represents a billing document for products or services provided to a customer.
Links to Other Tables:
Order: Links to the order from which the invoice was generated.
Product: Links to products included in the invoice.
#10. Activity
Description: A generic table that stores various types of activities like emails, tasks, phone calls, etc.
Links to Other Tables:
Account, Contact, Opportunity, Case: Links to these tables depending on the type and context of the activity.
#11. User
Description: Represents individuals who have access to the Dataverse environment (e.g., employees).
Links to Other Tables:
Account, Contact, Case, Opportunity: Users can be assigned to these records as owners or through specific roles.
12. Team
Description: Represents a group of users who work together on various projects or customer relationships.
Links to Other Tables:
User: Links to users who are part of the team.
Account, Opportunity, Case: Teams can be assigned to these records.
#13. Business Unit
Description: Represents a division within an organization that is used to segment data and control access.
Links to Other Tables:
User, Team: Users and teams are associated with a business unit.
Account, Contact: Can be segmented by business units for access control.
#14. Queue
Description: Stores work items that need to be processed by users or teams.
Links to Other Tables:
Case, Activity: Cases or activities can be placed in a queue for processing.
#15. Competitor
Description: Stores information about organizations that your company competes with.
Links to Other Tables:
Opportunity: Links to opportunities where the competitor is relevant.
#16. Campaign
Description: Represents marketing campaigns aimed at attracting customers or promoting products.
Links to Other Tables:
Lead, Contact, Opportunity: Tracks engagement related to the campaign.
#17. Goal
Description: Represents performance targets for sales, service, or other business metrics.
Links to Other Tables:
User, Team: Goals can be assigned to users or teams.
These tables work together in various ways to support a wide range of business processes, from sales and customer service to marketing and project management. The relationships between these tables allow for comprehensive data management and insights within the Dataverse ecosystem.