classDiagram
    class Customer {
        -String customerId
        -String name
        -String email
        -String phone
        -String deliveryAddress
        -List~Transaction~ purchaseHistory
        +placeOrder(Menu) Transaction
        +viewOrderHistory() List~Transaction~
        +isRealUser() boolean
        +updateProfile() void
    }

    class FoodItem {
        -String itemId
        -String name
        -String description
        -double price
        -String category
        -double popularityRating
        -boolean isAvailable
        +getPrice() double
        +getPopularityRating() double
        +setAvailability(boolean) void
    }

    class Menu {
        -String menuId
        -String name
        -List~FoodItem~ items
        +addItem(FoodItem) void
        +removeItem(FoodItem) void
        +getItemsByCategory(String) List~FoodItem~
        +searchItem(String) FoodItem
    }

    class Transaction {
        -String transactionId
        -Date orderDate
        -String status
        -double totalAmount
        -String paymentMethod
        +calculateTotal() double
        +addLineItem(FoodItem, int) void
        +updateStatus(String) void
    }

    class LineItem {
        -int quantity
        -double subtotal
        +getSubtotal() double
    }

    Customer "1" --> "0..*" Transaction : places
    Transaction "1" *-- "1..*" LineItem : contains
    LineItem "0..*" --> "1" FoodItem : references
    Menu "1" o-- "1..*" FoodItem : lists