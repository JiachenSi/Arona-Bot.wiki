```mermaid
erDiagram
    USERS {
        int id PK
        string name
        int pulls
    }
    STUDENTS {
        int id PK
        string title
        int is_regular
        string school
        string club
        string fullname
        int age
        string birthday
        int height
        string hobbies
        int rarity
        string designer
        string illustrator
        string voice
        date release_date_jp
        date release_date_gl
        string icon
    }
    FAVOR_TITLES {
        int id PK
        int student_id FK
        string title
        string path
    }
    WALLETS {
        int id PK
        int user_id FK
        int pyroxenes
        int credits
        int energy
    }
    USER_STUDENT {
        int user_id PK, FK
        int student_id PK, FK
        int copies
    }
    BANNERS {
        int id PK
        string name
        string type
        date start_date
        date end_date
    }
    BANNER_STUDENT {
        int banner_id PK,FK
        int student_id PK,FK
    }

    USERS ||--|| WALLETS : "has"
    USERS ||--o{ USER_STUDENT : "owns"
    STUDENTS ||--o{ USER_STUDENT : "collected as"
    STUDENTS ||--o{ FAVOR_TITLES : "has"
    BANNERS ||--o{ BANNER_STUDENT : "features"
    STUDENTS ||--o{ BANNER_STUDENT : "appears on"
```