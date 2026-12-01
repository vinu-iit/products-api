```mermaid
classDiagram
    class Product {
        <<abstract>>
        -Long id
        -String name
        -double price
        +getSummary() String*
        +getId() Long
        +getName() String
        +getPrice() double
    }
    class Discountable {
        <<interface>>
        +applyDiscount(double rate) void
        +getDiscountedPrice() double
    }
    class DigitalProduct {
        -String downloadUrl
        -        +applyDiscount(double rate) void
        +getDiscountedPrice() double
    }
    class PhysicalProduct {
        -double weightKg
        -String dimensions
        -double discountedPrice
        +getSummary() String
        +applyDiscount(double rate) void
        +getDiscountedPrice() double
    }
    Product <|-- DigitalProduct
    Product <|-- PhysicalProduct
    Discountable <|.. DigitalProduct
    Discountable <|.. PhysicalProduct
```double fileSizeMB
        -double discountedPrice
        +getSummary() String
