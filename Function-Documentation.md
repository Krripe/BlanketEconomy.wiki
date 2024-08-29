# Function Documentation

This section provides detailed documentation for each function available in the **BlanketEconomy API**. These functions are designed to help developers manage in-game currencies effectively, both virtual and item-based.

## 1. `getBalance`

**Signature**: `getBalance(playerId: UUID, currencyType: String): BigDecimal`

- **Description**: Retrieves the balance of a specific player for a given currency type.
- **Parameters**:
  - `playerId` (UUID): The UUID of the player.
  - `currencyType` (String): The type of currency.
- **Returns**: `BigDecimal` - The balance of the player in the specified currency.
- **Example**:
  ```kotlin
  val balance = api.getBalance(playerUUID, "gold_coin")
  println("Player balance: $balance")

## 2. `setBalance`

`setBalance(playerId: UUID, balance: BigDecimal, currencyType: String)`

- **Description**: Sets the balance of a specific player for a given currency type.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`balance`**: The new balance to set as a `BigDecimal`.
- **`currencyType`**: The type of currency as a `String`.

### Example:
```kotlin
api.setBalance(playerUUID, BigDecimal(1000), "gold_coin")
```

## 3. `addBalance`

`addBalance(playerId: UUID, amount: BigDecimal, currencyType: String)`

- **Description**: Adds a specific amount to the balance of a player for a given currency type.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`amount`**: The amount to add to the balance as a `BigDecimal`.
- **`currencyType`**: The type of currency as a `String`.

### Example:
```kotlin
api.addBalance(playerUUID, BigDecimal(500), "cobble_coin")
```
## 4. `subtractBalance`

`subtractBalance(playerId: UUID, amount: BigDecimal, currencyType: String): Boolean`

- **Description**: Subtracts a specific amount from the balance of a player for a given currency type. Returns `true` if the transaction was successful, `false` otherwise (e.g., if the player does not have enough funds).

### Parameters:
- **`playerId`**: The UUID of the player.
- **`amount`**: The amount to subtract from the balance as a `BigDecimal`.
- **`currencyType`**: The type of currency as a `String`.

### Returns:
- `Boolean`: `true` if the balance was successfully subtracted; `false` otherwise.

### Example:
```kotlin
val success = api.subtractBalance(playerUUID, BigDecimal(100), "gold_coin")
if (success) {
    println("Balance subtracted successfully.")
} else {
    println("Insufficient funds.")
}
```

## 5. `transfer`

`transfer(fromPlayerId: UUID, toPlayerId: UUID, amount: BigDecimal, currencyType: String): Boolean`

- **Description**: Transfers a specific amount of currency from one player to another. Returns `true` if the transfer was successful, `false` if the sender does not have enough funds.

### Parameters:
- **`fromPlayerId`**: The UUID of the player sending the currency.
- **`toPlayerId`**: The UUID of the player receiving the currency.
- **`amount`**: The amount to transfer as a `BigDecimal`.
- **`currencyType`**: The type of currency as a `String`.

### Returns:
- `Boolean`: `true` if the transfer was successful; `false` otherwise.

### Example:
```kotlin
val transferSuccess = api.transfer(fromPlayerUUID, toPlayerUUID, BigDecimal(150), "gold_coin")
if (transferSuccess) {
    println("Transfer completed successfully.")
} else {
    println("Transfer failed: insufficient funds.")
}
```

## 6. `addEventListener`

`addEventListener(listener: EconomyEventListener)`

- **Description**: Adds an event listener to the economy system. The listener will be notified of specific events, such as when a player's balance changes or when a transaction occurs.

### Parameters:
- **`listener`**: An instance of `EconomyEventListener` that defines methods to handle different economy-related events.

### Example:
```kotlin
val myListener = object : EconomyEventListener {
    override fun onBalanceChanged(playerId: UUID, currencyType: String, newBalance: BigDecimal) {
        println("Player $playerId has a new balance of $newBalance $currencyType.")
    }

    override fun onAchievementUnlocked(playerId: UUID, achievement: String) {
        println("Player $playerId unlocked the achievement: $achievement.")
    }
}

// Adding the listener to the API
api.addEventListener(myListener)
```

## 7. `removeEventListener`

`removeEventListener(listener: EconomyEventListener)`

- **Description**: Removes a previously added event listener from the economy system. This stops the listener from receiving further economy-related events.

### Parameters:
- **`listener`**: An instance of `EconomyEventListener` that was previously added to the economy system.

### Example:
```kotlin
// Assuming `myListener` was previously added
api.removeEventListener(myListener)
```

## 8. `conditionalTransaction`

`conditionalTransaction(playerId: UUID, amount: BigDecimal, currencyType: String, condition: (BigDecimal) -> Boolean): Boolean`

- **Description**: Performs a transaction that subtracts a specific amount from a player's balance only if a given condition is met. Returns `true` if the transaction was successful and the condition was satisfied; otherwise, returns `false`.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`amount`**: The amount to subtract from the balance as a `BigDecimal`.
- **`currencyType`**: The type of currency as a `String`.
- **`condition`**: A lambda function that takes the current balance as a `BigDecimal` and returns a `Boolean`. The transaction will only occur if this condition is `true`.

### Returns:
- `Boolean`: `true` if the condition was met and the transaction was successful; `false` otherwise.

### Example:
```kotlin
val condition: (BigDecimal) -> Boolean = { balance -> balance > BigDecimal(500) }
val result = api.conditionalTransaction(playerUUID, BigDecimal(100), "gold_coin", condition)

if (result) {
    println("Transaction successful!")
} else {
    println("Transaction failed: Condition not met or insufficient funds.")
}
```

## 9. `logTransaction`

`logTransaction(playerId: UUID, currencyType: String, amount: BigDecimal, type: String)`

- **Description**: Logs a transaction for a player, including details such as the amount, currency type, and transaction type. This is useful for keeping track of all transactions in the economy.

### Parameters:
- **`playerId`**: The UUID of the player involved in the transaction.
- **`currencyType`**: The type of currency as a `String`.
- **`amount`**: The amount involved in the transaction as a `BigDecimal`.
- **`type`**: A `String` describing the type of transaction (e.g., `"credit"`, `"debit"`, `"transfer_in"`, `"transfer_out"`).

### Example:
```kotlin
api.logTransaction(playerUUID, "gold_coin", BigDecimal(150), "credit")
println("Transaction logged for player $playerUUID.")
```

## 10. `getTransactionHistory`

`getTransactionHistory(playerId: UUID): List<Transaction>`

- **Description**: Retrieves the transaction history for a specific player. This includes all recorded transactions, such as credits, debits, and transfers.

### Parameters:
- **`playerId`**: The UUID of the player whose transaction history is being requested.

### Returns:
- `List<Transaction>`: A list of `Transaction` objects that contain details about each transaction.

### Example:
```kotlin
val history = api.getTransactionHistory(playerUUID)
history.forEach { transaction ->
    println("Transaction Type: ${transaction.type}, Amount: ${transaction.amount}, Currency: ${transaction.currencyType}")
}
```

## 11. `createCurrency`

`createCurrency(name: String, lore: String, material: String, customModelData: Int, balanceStart: BigDecimal): Boolean`

- **Description**: Creates a new type of currency in the economy system with specified properties such as name, lore, material, custom model data, and starting balance. Returns `true` if the currency was successfully created; otherwise, returns `false`.

### Parameters:
- **`name`**: The display name of the currency as a `String`.
- **`lore`**: A description or lore for the currency as a `String`.
- **`material`**: The Minecraft material type of the currency item (e.g., `"minecraft:paper"`) as a `String`.
- **`customModelData`**: An `Int` representing the custom model data for the currency item.
- **`balanceStart`**: The starting balance for the currency as a `BigDecimal`.

### Returns:
- `Boolean`: `true` if the currency was created successfully; `false` otherwise.

### Example:
```kotlin
val success = api.createCurrency("Emerald Coin", "A special emerald currency", "minecraft:emerald", 4567, BigDecimal(100))
if (success) {
    println("Currency created successfully!")
} else {
    println("Failed to create currency.")
}
```

## 12. `hasEnoughFunds`

`hasEnoughFunds(playerId: UUID, amount: BigDecimal, currencyType: String): Boolean`

- **Description**: Checks if a player has enough funds in a specific currency to cover a given amount. Returns `true` if the player has sufficient funds; otherwise, returns `false`.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`amount`**: The amount to check against the player's balance as a `BigDecimal`.
- **`currencyType`**: The type of currency as a `String`.

### Returns:
- `Boolean`: `true` if the player has enough funds; `false` otherwise.

### Example:
```kotlin
val hasFunds = api.hasEnoughFunds(playerUUID, BigDecimal(250), "gold_coin")
if (hasFunds) {
    println("Player has enough funds.")
} else {
    println("Player does not have enough funds.")
}
```

## 13. `manageInventory`

`manageInventory(playerId: UUID, itemStack: ItemStack, action: InventoryAction): Boolean`

- **Description**: Manages a player's inventory by adding, removing, or checking for items based on the specified action. Returns `true` if the action was successful; otherwise, returns `false`.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`itemStack`**: The `ItemStack` representing the item to manage in the inventory.
- **`action`**: The `InventoryAction` specifying the action to perform (e.g., `ADD`, `REMOVE`, `CHECK`).

### Returns:
- `Boolean`: `true` if the inventory action was successful; `false` otherwise.

### Example:
```kotlin
val itemStack = ItemStack(Items.DIAMOND, 5)
val actionSuccess = api.manageInventory(playerUUID, itemStack, InventoryAction.ADD)

if (actionSuccess) {
    println("Items added to inventory successfully.")
} else {
    println("Failed to add items to inventory.")
}
```

## 14. `processBatchTransactions`

`processBatchTransactions(transactions: List<Transaction>): Boolean`

- **Description**: Processes a list of transactions in a batch. This is useful for handling multiple transactions efficiently. Returns `true` if all transactions were processed successfully; otherwise, returns `false`.

### Parameters:
- **`transactions`**: A list of `Transaction` objects to be processed.

### Returns:
- `Boolean`: `true` if all transactions were successfully processed; `false` if any transaction failed.

### Example:
```kotlin
val transactions = listOf(
    Transaction(playerUUID1, "gold_coin", BigDecimal(100), "credit", System.currentTimeMillis()),
    Transaction(playerUUID2, "cobble_coin", BigDecimal(50), "debit", System.currentTimeMillis())
)

val batchSuccess = api.processBatchTransactions(transactions)
if (batchSuccess) {
    println("Batch transactions processed successfully.")
} else {
    println("Failed to process some transactions in the batch.")
}
```

## 15. `addCurrencyItem`

`addCurrencyItem(playerId: UUID, itemStack: ItemStack, amount: Int): Boolean`

- **Description**: Adds a specified amount of a currency item to a player's inventory. Returns `true` if the items were added successfully; otherwise, returns `false`.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`itemStack`**: The `ItemStack` representing the currency item to add.
- **`amount`**: The amount of the item to add as an `Int`.

### Returns:
- `Boolean`: `true` if the items were added successfully; `false` otherwise.

### Example:
```kotlin
val currencyItem = ItemStack(Items.DIAMOND, 1) // Example item as currency
val success = api.addCurrencyItem(playerUUID, currencyItem, 5)

if (success) {
    println("Currency items added successfully.")
} else {
    println("Failed to add currency items.")
}
```

## 16. `removeCurrencyItem`

`removeCurrencyItem(playerId: UUID, itemStack: ItemStack, amount: Int): Boolean`

- **Description**: Removes a specified amount of a currency item from a player's inventory. Returns `true` if the items were removed successfully; otherwise, returns `false`.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`itemStack`**: The `ItemStack` representing the currency item to remove.
- **`amount`**: The amount of the item to remove as an `Int`.

### Returns:
- `Boolean`: `true` if the items were removed successfully; `false` otherwise.

### Example:
```kotlin
val currencyItem = ItemStack(Items.DIAMOND, 1) // Example item as currency
val success = api.removeCurrencyItem(playerUUID, currencyItem, 2)

if (success) {
    println("Currency items removed successfully.")
} else {
    println("Failed to remove currency items.")
}
```

## 17. `transferCurrencyItem`

`transferCurrencyItem(fromPlayerId: UUID, toPlayerId: UUID, itemStack: ItemStack, amount: Int): Boolean`

- **Description**: Transfers a specified amount of a currency item from one player's inventory to another's. Returns `true` if the transfer was successful; otherwise, returns `false`.

### Parameters:
- **`fromPlayerId`**: The UUID of the player from whom the currency item is to be transferred.
- **`toPlayerId`**: The UUID of the player to whom the currency item is to be transferred.
- **`itemStack`**: The `ItemStack` representing the currency item to transfer.
- **`amount`**: The amount of the item to transfer as an `Int`.

### Returns:
- `Boolean`: `true` if the items were transferred successfully; `false` otherwise.

### Example:
```kotlin
val currencyItem = ItemStack(Items.EMERALD, 1) // Example item as currency
val success = api.transferCurrencyItem(playerUUID1, playerUUID2, currencyItem, 3)

if (success) {
    println("Currency items transferred successfully.")
} else {
    println("Failed to transfer currency items.")
}
```

## 18. `getCurrencyItemBalance`

`getCurrencyItemBalance(playerId: UUID, itemStack: ItemStack): Int`

- **Description**: Retrieves the balance of a specific currency item in a player's inventory. This function returns the total count of the specified item that the player possesses.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`itemStack`**: The `ItemStack` representing the currency item to check.

### Returns:
- `Int`: The total count of the specified currency item in the player's inventory.

### Example:
```kotlin
val currencyItem = ItemStack(Items.GOLD_INGOT, 1) // Example item as currency
val balance = api.getCurrencyItemBalance(playerUUID, currencyItem)

println("Player has $balance of the specified currency item.")
```

## 19. `hasEnoughCurrencyItems`

`hasEnoughCurrencyItems(playerId: UUID, itemStack: ItemStack, amount: Int): Boolean`

- **Description**: Checks if a player has at least a specified amount of a particular currency item in their inventory. Returns `true` if the player has enough items; otherwise, returns `false`.

### Parameters:
- **`playerId`**: The UUID of the player.
- **`itemStack`**: The `ItemStack` representing the currency item to check.
- **`amount`**: The minimum amount of the item required as an `Int`.

### Returns:
- `Boolean`: `true` if the player has the required amount of the currency item; `false` otherwise.

### Example:
```kotlin
val currencyItem = ItemStack(Items.DIAMOND, 1) // Example item as currency
val hasEnough = api.hasEnoughCurrencyItems(playerUUID, currencyItem, 5)

if (hasEnough) {
    println("Player has enough currency items.")
} else {
    println("Player does not have enough currency items.")
}
```

## 20. `getCurrencyItemType`

`getCurrencyItemType(itemStack: ItemStack): String?`

- **Description**: Retrieves the type of currency associated with a specific `ItemStack`. This is useful for determining what type of currency an item represents in the economy system. Returns the currency type as a `String`, or `null` if the item is not a recognized currency.

### Parameters:
- **`itemStack`**: The `ItemStack` representing the item to check for a currency type.

### Returns:
- `String?`: The type of currency as a `String`, or `null` if the item does not correspond to any currency.

### Example:
```kotlin
val itemStack = ItemStack(Items.GOLD_INGOT, 1) // Example item as currency
val currencyType = api.getCurrencyItemType(itemStack)

if (currencyType != null) {
    println("The item is a currency of type: $currencyType.")
} else {
    println("The item is not a recognized currency.")
}
```