erDiagram
    roles ||--o{ users : has

    customers ||--o{ tickets : creates

    users ||--o{ tickets : assigned_or_created
    tickets ||--o{ ticket_comments : has
    users ||--o{ ticket_comments : writes

    tickets ||--o{ ticket_status_histories : has
    users ||--o{ ticket_status_histories : changes

    roles {
        int id PK
        varchar name
        text description
        datetime created_at
    }

    users {
        int id PK
        int role_id FK
        varchar full_name
        varchar email
        varchar phone
        varchar status
        datetime created_at
        datetime updated_at
    }

    customers {
        int id PK
        varchar full_name
        varchar phone
        varchar email
        varchar company_name
        datetime created_at
        datetime updated_at
    }

    tickets {
        int id PK
        varchar ticket_code
        int customer_id FK
        varchar title
        text description
        varchar channel
        varchar priority
        varchar status
        int assigned_to_user_id FK
        int created_by_user_id FK
        datetime created_at
        datetime updated_at
        datetime closed_at
    }

    ticket_comments {
        int id PK
        int ticket_id FK
        int user_id FK
        varchar comment_type
        text content
        datetime created_at
    }

    ticket_status_histories {
        int id PK
        int ticket_id FK
        int changed_by_user_id FK
        varchar from_status
        varchar to_status
        text note
        datetime changed_at
    }