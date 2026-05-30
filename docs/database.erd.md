
```mermaid
---
title: MarketPlace Entity Relationship Diagram
---
erDiagram
    USER {
        uuid id PK
        varchar email UK 
        varchar document UK
        varchar full_name
        varchar company_name
        varchar fantasy_name
        varchar password_hash
        date birth_date

        uuid legal_nature_id FK
        uuid store_id FK "optional"
    }

    USER_LOG {

    }

    ADDRESS {
        uuid id PK
        boolean is_main
        varchar name
        varchar street
        varchar complement "optional"
        varchar cep
        varchar number
        varchar city
        varchar neighborhood

        uuid country_id FK
        uuid user_id FK
    }

    ORDER_BATCH {

    }

    STORE
    STORE_LOG
    ORDER {
        uuid id PK
        integer price




        uuid product_id FK
        uuid store_id FK
    }
    ORDER_LOG
    SHIP
    SHIP_LOG
    REVIEW
    PRODUCT
    PRODUCT_CATEGORY
    PRODUCT_SUB_CATEGORY
    PRODUCT_COLOR
    
    USER }|--o| STORE : CAN_HAVE_A
    USER o|--|| CUSTOMER : IS_A

    ADDRESS }|--|| USER : HAVE

    STORE }|--o{ PRODUCT : HAVE
    STORE ||--o{ ORDER : SELL_PRODUCT
    
    PRODUCT }|--o{ ORDER : IS_ORDERED
    PRODUCT }|--|| PRODUCT_CATEGORY : CATEGORY 
    PRODUCT }|--|| PRODUCT_SUB_CATEGORY : SUB_CATEGORY 
    PRODUCT }|--|{ PRODUCT_COLOR : COLOR 

    ORDER_BATCH ||--|{ ORDER : BELONGS_TO

    USER ||--O{ ORDER : ORDER_PRODUCT
    
    SHIP ||--|| ORDER : SHIP_ORDER_TO_USER
    SHIP }O--|| USER : IS_SHIPPED_TO

    REVIEW }o--|| USER : REVIEW
    REVIEW }o--|| PRODUCT : IS_REVIEWED

    USER_LOG  }o--||  USER : HAVE
    STORE_LOG }o--|| STORE : HAVE
    ORDER_LOG }o--|| ORDER : HAVE
    SHIP_LOG }o--|| SHIP : HAVE
```