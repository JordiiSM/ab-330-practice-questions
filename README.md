# AB-330 practice questions with answers and explanations

10 original practice questions for **AB-330: Microsoft Certified: Supply Chain Management AI Consultant Associate**, each with the correct answer, a short explanation and links to the official documentation it is based on.

These questions are written from the official skills outline. They are not copied from the real exam and are not a substitute for the official study guide.

## Exam domains

| Domain | Weight |
| --- | --- |
| Implement the design to retire process | 5–10% |
| Implement the forecast to plan process | 1–5% |
| Implement the inventory to deliver process | 20–25% |
| Implement the order to cash process | 20–25% |
| Implement the plan to produce process | 1–5% |
| Implement the source to pay process | 30–35% |

Always check the current outline on the vendor's exam page before you book: weights and objectives change.

## Questions

Try each question before opening the answer.

### Question 1

*Domain: Implement the inventory to deliver process*

A planner uses a safety stock journal and wants the proposed minimum to equal the average issue during the item's lead time plus a 10 percent buffer. How should you set the Calculate proposal dialog box?

- **A.** Select Use service level and enter a Multiplication factor of 1.1
- **B.** Select Use average issue during lead time and enter a Multiplication factor of 1.1
- **C.** Select Use average issue during lead time and leave the factor at 1.0, with a Lead time margin of 10
- **D.** Select Use service level and choose a level of 10 percent

<details>
<summary>Show answer</summary>

**Correct answer: B**

Use average issue during lead time bases the proposal on average issue, and a Multiplication factor of 1.1 adds a 10 percent buffer. Lead time margin is tempting, but it extends the lead time by a value rather than increasing the result by a percentage, so it doesn't meet the requirement.

References:
- [Use the safety stock journal to update minimum coverage for items](https://learn.microsoft.com/en-us/dynamics365/supply-chain/master-planning/safety-stock-journal)

</details>

### Question 2

*Domain: Implement the inventory to deliver process*

A transportation coordinator at a flooring distributor must compare every applicable carrier for a load, with rates and total transit time, and then choose one manually. Which function of the rate route workbench should the coordinator use?

- **A.** Rate
- **B.** Rate shop
- **C.** Scheduled route
- **D.** Route

<details>
<summary>Show answer</summary>

**Correct answer: B**

Rate shop finds all the carriers and rates and lists each option with its rate and total transit time, so the coordinator can assign one. Rate is tempting, but it finds only the carrier that costs the least, so there is nothing to compare. Route finds the applicable routes, and Scheduled route finds an auto-generated route based on predefined segments.

References:
- [Plan loads and shipments by using the outbound load planning workbench](https://learn.microsoft.com/en-us/dynamics365/supply-chain/transportation/use-load-planning-workbench-plan-loads-shipments)

</details>

### Question 3

*Domain: Implement the order to cash process*

A key customer orders using its own part numbers, not those of your company. Order clerks must be able to find products by the customer part number when they add lines to the sales order of that customer. What should you set up on the customer account?

- **A.** A sellable days rule for the items
- **B.** An approved customer group for the items
- **C.** External item descriptions for the items
- **D.** A customer-specific fulfillment policy

<details>
<summary>Show answer</summary>

**Correct answer: C**

External item descriptions on the customer account map your internal item number to the external item number and description that the customer uses, and users can search on those values when adding a sales order line. An approved customer group controls who may buy an item, so it does not let clerks search by the customer terminology.

References:
- [Use external item identifiers to add products to orders](https://learn.microsoft.com/en-us/dynamics365/supply-chain/sales-marketing/external-item-product-search-lookup)

</details>

### Question 4

*Domain: Implement the design to retire process*

A cold chain operator has location directive queries that select heavy frozen items by listing a series of filter codes. You need to simplify these queries so that they search for one value that represents the codes. Which should you configure?

- **A.** A customer product filter
- **B.** A generally available product
- **C.** A vendor product filter
- **D.** A product filter group

<details>
<summary>Show answer</summary>

**Correct answer: D**

Product filter groups organize filter codes and are helpful when a location directive query should search for the group instead of a series of codes. Customer and vendor product filters specify which items those parties can access, and generally available products make items available to them, so none of these simplifies a directive query.

References:
- [Configure product filters for warehouse transactions](https://learn.microsoft.com/en-us/dynamics365/supply-chain/warehousing/filters-and-filter-codes)

</details>

### Question 5

*Domain: Implement the forecast to plan process*

A planner changes the quantity on a planned purchase order but isn't ready to create the purchase order yet. The change must survive the next regenerative master planning run. What should the planner do with the planned order before that run starts?

- **A.** Firm it with the Firm button
- **B.** Change its status to Completed
- **C.** Change its status to Approved
- **D.** Leave its status as Unprocessed

<details>
<summary>Show answer</summary>

**Correct answer: C**

Approved planned orders are treated as fixed and expected supply, so later runs don't modify or delete them, and the order stays a planned order. Completed is tempting, but the system treats it the same way as Unprocessed, and such orders are deleted during the next run. Firming would create the real purchase order, which the planner isn't ready to do.

References:
- [View, manage, and approve planned orders](https://learn.microsoft.com/en-us/dynamics365/supply-chain/master-planning/planning-optimization/approved-planned-order)

</details>

### Question 6

*Domain: Implement the design to retire process*

A tools manufacturer values a set of existing items that have inventory transactions with a weighted average model, and wants to move them to a standard cost inventory model. You need to recommend how to make the change. What should you do?

- **A.** Activate standard costs for the items in a planned cost version
- **B.** Run an on-hand consistency check, and then replace the item groups
- **C.** Run a standard cost conversion for the selected items
- **D.** Run inventory recalculation, and then enable a fixed receipt price

<details>
<summary>Show answer</summary>

**Correct answer: C**

Customers who want to change existing items to a standard cost inventory model must use standard cost conversions, which require an inventory close and a dedicated costing version, and which change the item model group on completion. A planned cost version does not value transactions and does not change the inventory model. Fixed receipt price still leaves issues at the running average, so the item would not be on standard cost.

References:
- [Prerequisites for standard costs](https://learn.microsoft.com/en-us/dynamics365/supply-chain/cost-management/prerequisites-standard-costs)
- [Standard cost conversion overview](https://learn.microsoft.com/en-us/dynamics365/supply-chain/cost-management/standard-cost-conversion-overview)
- [Inventory costing FAQ](https://learn.microsoft.com/en-us/dynamics365/supply-chain/cost-management/inventory-costing-faq)

</details>

### Question 7

*Domain: Implement the source to pay process*

A distributor pays inbound freight on purchase orders. The freight is itemized separately and is owed to the vendor, and the requirement is that it becomes part of the cost of the purchased items. How should you set up the posting of the charges code?

- **A.** Debit type Item, credit type Customer/Vendor
- **B.** Debit type Ledger account, credit type Customer/Vendor
- **C.** Debit type Customer/Vendor, credit type Item
- **D.** Debit type Customer/Vendor, credit type Ledger account

<details>
<summary>Show answer</summary>

**Correct answer: A**

For a vendor charge, a credit type of Customer/Vendor adds the charge to the vendor's account and a debit type of Item adds it to the item cost. A debit type of Ledger account with the same credit is the tempting alternative, but it records the charge as an expense, so it fails the requirement to include freight in the item cost.

References:
- [Create charges codes](https://learn.microsoft.com/en-us/dynamics365/finance/accounts-receivable/create-charges-codes)

</details>

### Question 8

*Domain: Implement the order to cash process*

A juice manufacturer produces a private-label product that may be sold only to two specific customers. A user who adds this item to a sales order for any other customer must be stopped with an error. What should you configure?

- **A.** A sales agreement between the company and each of the two customers
- **B.** An external item description for the item on each of the two customers
- **C.** Approved customer list relationships with the Warning only check method
- **D.** Approved customer list relationships with the Not allowed check method

<details>
<summary>Show answer</summary>

**Correct answer: D**

The approved customer list relates customers to items, and the Not allowed check method shows an error and prevents the user from continuing when the customer and item are not authorized. Warning only uses the same list but lets the user continue, so it fails the requirement to stop the transaction.

References:
- [Approved customer lists](https://learn.microsoft.com/en-us/dynamics365/supply-chain/sales-marketing/approved-customer-lists)

</details>

### Question 9

*Domain: Implement the forecast to plan process*

For the next seven days, a planner doesn't want existing planned orders to change or new planned orders to appear in one specific master plan. Other master plans must keep their current behaviour. What should you do on that master plan?

- **A.** Set the Action message option to Yes and enter 7 days.
- **B.** Set the Freeze option to Yes and enter 7 days.
- **C.** Set the Coverage option to Yes and enter 7 days.
- **D.** Set the Firming option to Yes and enter 7 days.

<details>
<summary>Show answer</summary>

**Correct answer: B**

The freeze time fence is the period in which existing planned orders aren't changed and no new ones are suggested, and setting it on the master plan overrides the coverage group only for that plan. The firming time fence is tempting, but it automatically converts planned orders into real orders, which isn't the requirement. The coverage time fence sets the planning horizon and would exclude demand after seven days.

References:
- [Master plans overview](https://learn.microsoft.com/en-us/dynamics365/supply-chain/master-planning/master-plans)

</details>

### Question 10

*Domain: Implement the plan to produce process*

A machinery manufacturer wants the calculated cost of its products to show setup time and run time as separate cost contributions from its routing operations. You need to configure the cost segmentation. What should you do?

- **A.** Assign cost groups of the Direct materials type to the items on the BOM
- **B.** Assign cost groups of the Indirect type to surcharges in the costing sheet
- **C.** Assign a cost group of the Direct outsourcing type to a service product
- **D.** Assign cost groups of the Direct manufacturing type to the cost categories for setup and run

<details>
<summary>Show answer</summary>

**Correct answer: D**

Setup and run time are segmented through the cost groups assigned to the cost categories of the routing operations, and a direct manufacturing cost group is the type that can be assigned to cost categories. Indirect cost groups are the most tempting alternative, but they segment overhead calculated on the costing sheet rather than the direct setup and run cost. Direct material groups apply to items, and direct outsourcing groups classify purchased subcontracting services.

References:
- [Cost groups](https://learn.microsoft.com/en-us/dynamics365/supply-chain/cost-management/cost-groups)

</details>

## More practice

- [AB-330 sample questions on the web](https://www.certifydeck.com/en/certifications/ab-330/sample-questions), same format with instant feedback.
- [AB-330 practice test and mock exam](https://www.certifydeck.com/en/certifications/ab-330): 365 questions across all domains. You can start free without an account.

## About

Maintained by [CertifyDeck](https://www.certifydeck.com/en), where I build these question banks. Found a mistake or an outdated answer? Open an issue and I'll fix it here and in the bank.

Questions and explanations are licensed under [CC BY 4.0](LICENSE). This project is not affiliated with or endorsed by the certification vendor; exam names and codes are trademarks of their owners.
