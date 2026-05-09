This page explains the inventory concepts used in Pynventory.

The goal is to help contributors use the same language when discussing features, issues, and future changes.

## Product

A product is an item stored in the inventory.
The product is the main thing the app tracks.

## Product fields

The exact fields may change as the project grows, but a product can include information such as:

- item type (physical / digital)
- name
- brand
- category
- buy price
- sell price
- product type
- profit
- tax percentage
- stock amount

Future versions may also include:

- supplier
- date added
- last updated

## Buy price

The buy price is how much the product cost to acquire.

Example:

- buy price: 50

This means the product cost 50 in whatever currency the user is using.

## Sell price

The sell price is how much the product is expected to be sold for.

Example:

- sell price: 80

This means the product is expected to sell for 80.

## Profit

Profit is the difference between sell price and buy price.

Example:

- buy price: 50
- sell price: 80
- profit: 30

Profit is calculated automatically from the product prices.

## Quantity

Quantity means how many units of a product are currently in stock.

Example:

- product: Keyboard
- quantity: 5

Quantity is important for future features such as:

- selling products
- restocking products
- low-stock alerts
- inventory value reports

## Sale

A sale means one or more units of a product have been sold.

When quantity tracking exists, selling a product should reduce the product quantity.

Example:

- current quantity: 5
- sold quantity: 2
- new quantity: 3

The app should not allow selling more units than are available.

## Restock

Restock means adding more units of a product to inventory.

Example:

- current quantity: 3
- restocked quantity: 10
- new quantity: 13

Restock history may be added later if the team wants to track when stock was added.

## Supplier

A supplier is the person or company the product came from.

Supplier information is a future idea and should not be required for the early CLI version unless the team decides otherwise.

## Stock movement

Stock movement means any change to product quantity.

Examples:

- selling products
- restocking products
- correcting inventory counts

Stock movement history may be useful later, but the first step is adding simple quantity tracking.

## Current domain priority

The most important next domain decisions are:

- how quantity should be stored
- how selling products should work
- whether sell price below buy price should be blocked or only warned about
- how list output should show product information

These decisions should be discussed in GitHub issues before large implementation work begins.
