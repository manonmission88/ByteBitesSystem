```mermaid
classDiagram
direction LR

class Customer {
  +String customerId
  +String name
  -List~Transaction~ purchaseHistory
  +Boolean isVerified()
  +void addTransaction(tx: Transaction)
}

class FoodItem {
  +String itemId
  +String name
  +Decimal price
  +Float popularityRating
  +KindOfFood category
}

class KindOfFood {
  +String categoryId
  +String name
}

class ItemCatalog {
  -List~FoodItem~ items
  +void addItem(item: FoodItem)
  +void removeItem(itemId: String)
  +List~FoodItem~ getAllItems()
  +List~FoodItem~ filterByCategory(category: KindOfFood)
}

class Transaction {
  +String transactionId
  +Customer customer
  -List~FoodItem~ selectedItems
  +DateTime createdAt
  +Decimal calculateTotalCost()
}

Customer "1" --> "0..*" Transaction : purchaseHistory
Transaction "1" --> "1" Customer : customer
Transaction "1" --> "1..*" FoodItem : selectedItems
FoodItem "*" --> "1" KindOfFood : category
ItemCatalog "1" o-- "0..*" FoodItem : manages
```