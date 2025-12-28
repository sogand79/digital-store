## Discountcode

Represents a discount code that can be applied to a product or used by specific customers.

**Responsibilities:**

* Stores discount validity time
* Limits usage count
* Restricts usage to specific customers or products

---

## Shoppingbasket

Represents a customer’s shopping basket.

**Responsibilities:**

* Holds selected items
* Keeps track of the seller
* Applies discount codes
* Records creation time

---

## Transaction

Represents a financial transaction.

**Responsibilities:**

* Stores transaction amount
* Keeps tracking number
* Records transaction time

---

## Wallet

Represents a digital wallet.

**Responsibilities:**

* Stores wallet identifier
* Maintains a list of transactions
* Tracks financial activity

---

## Customer

Represents a user of the shop.

**Responsibilities:**

* Stores personal information
* Manages shopping baskets
* Owns a wallet
* Can leave comments on products

---

## Comment

Represents a product review written by a customer.

**Responsibilities:**

* Stores comment text
* Records comment time
* Links the comment to its author

---

## Product

Represents a product in the shop.

**Responsibilities:**

* Stores product identifier
* Maintains a list of customer comments

---

## Item

Represents a sellable inventory unit of a product.

**Responsibilities:**

* Stores quantity
* Links to a product
* Defines selling price

---

## Orderlist

Represents a placed order.

**Responsibilities:**

* Stores order identifier
* Links seller and item
* Records order time
* Applies discount code if available

---

## Seller

is one of the system people who charge the product sales.

**Responsibilities:**

* Manages product inventory
* Tracks orders

---

## Shop

The main container class for the entire system.

**Responsibilities:**

* Manages sellers
* Manages customers
* Stores products
* Handles discount codes
