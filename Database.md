In this document, we will discuss the database schema and the database design for the application.

## Database Design

The database schema is designed to store the user's information and the user's statistics. The database schema is designed to store the following information:

```mermaid
erDiagram
    USER {
        ObjectId *_id PK
        string *username "default: 'user'"
        string *email
        string *password
        Date *createdAt "default: Date.now, immutabe"
        Date *updatedAt "default: Date.now"
    }

    USER ||--|| COUNT : "has"
    COUNT {
        ObjectId *_id PK, FK
        int *count "default: 0, count > 0"
        Date *updatedAt "default: Date.now"
    }

    USER ||--|| MAXSTREAK : "has"
    MAXSTREAK {
        ObjectId *_id PK, FK
        int *streak "default: 0, streak > 0"
        Date *updatedAt "default: Date.now"
    }
```
