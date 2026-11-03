# Restaurant Inventory System

A command-line Java app that tracks a restaurant's ingredient stock and processes menu orders against it. Before an order goes through, it checks that every ingredient in the dish's recipe is in stock. Only then does it deduct the amounts, so an order is never half-filled.

## Features

- **View stock levels:** lists every ingredient with its quantity and unit
- **Place orders:** order a menu item from the CLI (sample item: Cheeseburger = 1 Bun + 1 Beef Patty)
- **All-or-nothing order processing:** if any ingredient is short, the order is rejected and nothing is deducted
- **Case-insensitive lookups:** ingredient names are matched regardless of capitalization

## Design

| Class | Responsibility |
|---|---|
| `InventoryItem` | An ingredient with a name, quantity and unit, plus `restock()` and `deduct()` |
| `MenuItem` | A dish with a name, price and recipe stored as `Map<String, Integer>` (ingredient → amount needed) |
| `InventoryManager` | Stores inventory in a `HashMap`, prints stock levels, and processes orders in two passes: validate every ingredient, then deduct |
| `Main` | Seeds sample stock and runs the `Scanner`-based menu loop |

## Running It

Requires Java (JDK 8+).

```bash
javac *.java
java Main
```

```
=== Restaurant Inventory System ===
1. View Current Stock
2. Order Cheeseburger
3. Exit
```

## Tech

Java, object-oriented design, Java Collections (`HashMap`, `Map`), Git
