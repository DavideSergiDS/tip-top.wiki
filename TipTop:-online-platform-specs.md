Nowdays, finding skilled artisans who align with your specific needs can be a challenge. The process often requires tapping into local networks, building trust, and sometimes relying on word-of-mouth recommendations. Online platforms and social media groups have made it somewhat easier to discover artisans, but building a strong connection often still requires direct, personal interaction and shared understanding.

_ArtiExpress_ is online platform aiming to speedup and simplify the process of finding and booking local artisans based on specific locations or geographical areas.

## Platform capabilities

The functionalities and features of the application ensure the platform meets user needs while providing a seamless and secure experience.
 
### Core features

- _Location-Based Search_: allow users to search artisans by 
  - entering a city, zip code
  - using GPS for real-time localization
  - select an area of interest by interacting with a displayed map

- _Artisan Profiles_: detailed profiles showcasing artisan skills, experience, certifications, portfolio, and user reviews.

- _Booking System_: a calendar system that shows real-time availability and allows customers to book artisans.
Integration with payment gateways for seamless transactions.

- _Advanced Filters_: filters for skill type (e.g., carpenters, painters, tailors), budget, language, availability, and customer ratings.

- _Dynamic Pricing_: option for artisans to quote prices dynamically based on the complexity of the job or geographical demand.

- _Job Details & Negotiation_: allow customers to input detailed job requirements. An integrated messaging platform for discussing specifics or negotiating terms before finalizing a booking.

### Nice to have features

- _Escrow System_: secure payments held in escrow until the job is completed, ensuring trust on both sides.

- _Community Building_: create a community or forum where artisans and customers can share feedback, tips, or collaborate on projects.


### Upfront challenges


Launching and scaling a platform for artisan booking comes with several upfront challenges that need to be addressed to ensure a smooth operation and sustainable growth:

- _Artisan Availability_: balancing customer demand with artisan schedules. Introducing flexibility through a rescheduling feature or waitlists.

- _Complex Booking Process_: simplifying the booking process with user-friendly interfaces and guided forms for specifying job details.

- _Regulatory Compliance_: ensuring compliance with local labor laws or taxation for artisans who use the platform professionally.

### Revenue model

Revenue models define how a business earns income through its products or services. For artisan booking platform, it’s crucial to choose the right revenue model(s) to ensure profitability while offering value to both customers and artisans:

- _Commission-Based_: charge a percentage per successful booking.

- _Subscription Plans_: premium features for artisans to enhance their profiles or customer reach.

- _Sponsored Listings_: allow artisans to pay for better visibility.

- _Ad Revenue_: include relevant, non-intrusive ads for artisan-related tools or services. 

> :memo: **Note**: integrating advertisements into the platform might be a great idea, especially since many products and tools are directly relevant to artisan jobs. These ads can add value for both artisans and customers by promoting tools, materials, or services they might already be considering.


## Actors and performance agreement
Main users of the platform are _Artisans_ and _Customers_.

Customers search and apply for work performance with application. Here the flow explained in details: 
```mermaid
---
title: Work performance states
---
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Evaluating
    Evaluating-->Rejected
    Rejected-->[*]
    Evaluating-->Accepted
    Accepted-->Revising
    Revising-->Submitted
    Revising-->InProgress
    InProgress-->Revising: (optional update)
    InProgress-->Done
    Done-->Paid
    Paid-->[*]
```

## Use cases

```mermaid
flowchart LR
    Customer@{ shape: circle, label: "Customer" }
    
    Customer --> id1.1(Search for perf.)
        id1.1 --> id1.1.1(by artisan)
        id1.1 --> id1.1.2(by work topic)
        id1.1 --> id1.1.3(by location)
        
    Customer --> id1.2(Create perf. request)
        id1.2 --> id1.2.1(Select artisan)
        id1.2 --> id1.2.2(Compile perf. request) --> id1.2.2.1(Select availability dates)
        id1.2.2 --> id1.2.2.1(Submit perf. request)
        id1.2 --> id1.2.3(Check details)
            id1.2.3 --> id1.2.3.2(Update)
            id1.2.3 --> id1.2.3.3(Cancel)
            id1.2.3 --> id1.6
        
    Customer --> id1.3(Monitor/Follow PR)
        id1.3 --> id1.2.3
        id1.3 --> id1.3.2(Revise PR)
            id1.3.2 --> id1.2.3
            id1.3.2 --> id1.4
        id1.3 --> id1.3.1(Handle in-progress PR)
            id1.3.1 --> id1.3.1.1(Start)
            id1.3.1 --> id1.3.1.2(Pause)
        id1.3 --> id1.3.3(Conclude in-progress PR)
            id1.3.3 --> id1.4
    
    id1.4(PR Payment)
    
    Customer --> id1.5(Submit feedback)
    Customer --> id1.6(Chat with users)
        id1.6 --> id1.6.1(With customers)
        id1.6 --> id1.6.2(With Artisan)

```

```mermaid
flowchart LR
    Artisan@{ shape: circle, label: "Artisan" }
    Artisan --> id1.2(Handle incoming PR)
        id1.2 --> id1.2.3.2(List PRs)
        id1.2 --> id1.2.3.1(Check details)
    Artisan --> id1.3(Monitor/Follow PR)
        id1.3 --> id1.2.3.1
        id1.3 --> id1.3.2(Revise PR)
        id1.3 --> id1.3.1(Handle in-progress PR)
            id1.3.1 --> id1.3.1.1(Start)
            id1.3.1 --> id1.3.1.2(Pause)
        id1.3 --> id1.3.3(Conclude in-progress PR)
    
    Artisan --> id1.4(Submit feedback)
```

### Behavioral details


#### Revise PR

With this use case , artisan and/or customer might update the datails of performance, by adding/removing things or proceeding with a partial payment of what has been done.

Platform offers different options to execute a payment:
- integrated platform via standard banking circuits (directly tracked by the platform)
- external payments (where customers and artisans have to track manually via the double confirmation mechanism)

> TODO: sequence diagram for more details


#### Conclude in-progress PR
Customer and artisan have to conclude a PR together with a process which requires a double confirmation.

> TODO: sequence diagram for more details

## Backend
### Database

```mermaid
erDiagram
    CUSTOMER {
        int id PK
        string name
        string email
        string location
    }
    ARTISAN {
        int id PK
        string name
        string email
        string location
        string skills
    }
    WORKING_AREA {
        int id PK
        string name
    }
    PERFORMANCE_REQUEST {
        int id PK
        int customer_id FK
        int artisan_id FK
        string topic
        string description
        date requested_date
        string state
    }
    INVOICE {
        int id PK
        int performance_request_id FK
        decimal total_amount
        date issued_date
        string status
    }
    INVOICE_HISTORY {
        int id PK
        int invoice_id FK
        decimal total_amount
        date changed_at
        string status
        string change_note
    }
    TASK {
        int id PK
        int invoice_id FK
        string description
        decimal price
        string status
    }
    PAYMENT_CHUNK {
        int id PK
        int performance_request_id FK
        decimal amount
        date paid_date
        string status
    }
    AVAILABILITY {
        int id PK
        int artisan_id FK
        date available_date
    }
    FEEDBACK {
        int id PK
        int performance_request_id FK
        int author_id FK
        string author_type
        string content
        int rating
        date submitted_at
    }
    CHAT {
        int id PK
        int performance_request_id FK
        int sender_id FK
        string sender_type
        string message
        date sent_at
    }

    CUSTOMER ||--o{ PERFORMANCE_REQUEST : creates
    ARTISAN ||--o{ PERFORMANCE_REQUEST : receives
    ARTISAN ||--o{ AVAILABILITY : has
    ARTISAN ||--o{ ARTISAN_WORKING_AREA : covers
    WORKING_AREA ||--o{ ARTISAN_WORKING_AREA : covered_by
    PERFORMANCE_REQUEST ||--|| INVOICE : has
    INVOICE_HISTORY ||--o{ TASK : includes
    INVOICE ||--o{ INVOICE_HISTORY : has
    PERFORMANCE_REQUEST ||--o{ PAYMENT_CHUNK : paid_by
    PERFORMANCE_REQUEST ||--o{ FEEDBACK : receives
    PERFORMANCE_REQUEST ||--o{ CHAT : has
```


---
## Open points, notes
- [Ufficio camerale](https://www.ufficiocamerale.it/) , to verify company account via VAT number.