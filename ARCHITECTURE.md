# Architecture Overview - More-many

## System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Web["Web Application"]
        Mobile["Mobile App"]
    end
    
    subgraph API["API Gateway Layer"]
        Gateway["API Gateway"]
        Auth["Authentication Service"]
    end
    
    subgraph Core["Core Services"]
        User["User Service"]
        Reward["Reward Service"]
        Transaction["Transaction Service"]
    end
    
    subgraph Data["Data Layer"]
        UserDB["User Database"]
        RewardDB["Reward Database"]
        Cache["Redis Cache"]
    end
    
    subgraph Background["Background Jobs"]
        Scheduler["Daily Scheduler"]
        Notifier["Notification Service"]
    end
    
    subgraph External["External Services"]
        Payment["Payment Gateway"]
        Email["Email Service"]
    end
    
    Web -->|HTTP/REST| Gateway
    Mobile -->|HTTP/REST| Gateway
    Gateway --> Auth
    Auth --> User
    Gateway --> Reward
    Gateway --> Transaction
    
    User --> UserDB
    User --> Cache
    Reward --> RewardDB
    Reward --> Cache
    Transaction --> Transaction
    
    Scheduler -->|Trigger| Reward
    Reward --> Notifier
    Notifier --> Email
    Transaction --> Payment
    
    style Client fill:#e1f5ff
    style API fill:#f3e5f5
    style Core fill:#e8f5e9
    style Data fill:#fff3e0
    style Background fill:#fce4ec
    style External fill:#f1f8e9
```

## Component Description

### Client Layer
- **Web Application**: Browser-based interface for users to check and claim daily rewards
- **Mobile App**: Native or cross-platform mobile application

### API Gateway Layer
- **API Gateway**: Central entry point for all client requests with routing and rate limiting
- **Authentication Service**: Handles user authentication and authorization (tokens, sessions)

### Core Services
- **User Service**: Manages user profiles, preferences, and account information
- **Reward Service**: Core business logic for daily rewards calculation and distribution
- **Transaction Service**: Handles reward transactions and history

### Data Layer
- **User Database**: Persists user account data
- **Reward Database**: Stores reward history and claim records
- **Redis Cache**: In-memory cache for frequently accessed data

### Background Jobs
- **Daily Scheduler**: Cron jobs that trigger daily reward calculations and allocations
- **Notification Service**: Sends alerts to users about available rewards

### External Services
- **Payment Gateway**: Processes reward redemptions and payouts
- **Email Service**: Sends reward notifications and updates

## Data Flow

1. Users log in through the client (Web/Mobile)
2. Authentication is verified through the API Gateway
3. User requests trigger appropriate service calls
4. Services interact with databases and cache
5. Daily Scheduler runs background tasks to allocate rewards
6. Notifications are sent to users about their rewards
7. Users can redeem rewards through the Payment Gateway

---

*This architecture diagram was auto-generated for the More-many project.*
