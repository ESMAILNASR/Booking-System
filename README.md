# Booking-System
A Booking Web Application is an online platform that allows users to search and reserve services such as hotels and flights services. 

## System analysis 

### 1-Function requirement  
- 1-Booking hotel 
- 2-Booking flying 
- 3-search hotel or flying in external API 
- 4-filter booking 

### 2-Non-Function requirement 
- 1-the system should be able to handle process a certain hundreds with a seconds 
- 2-the system shall have an uptime of 99.9% munually (because different countries's time around world)
- 3-the system shall support up 1,200+ price search per seconds 

### key data like sky scanner 
- 160 million monthy users worldwide
- 100 million price searched per day
- 5.7 m booking per month
- read 1000+ booking per 5 second

  #### storage estimate
  5.7 million Booking per unit month \
  190k Booking per day -> suppose that size of store booking in database is 1000 Bytas or 1MD \
  190 * 1 MB = 190MB in day \
  if we want store for 10 year then 190 * 365 * 10 = 693500 MB / 1000 = 693.5 GM

  #### Bandwidth estimate
  100 million search per day \
  100 million * .5 MB \
  50 million MB/day / 24 \ 
  2083333.33 MB/hour / 1000  \
  2083.33333 GB/hour 
  

## System Design Architecture

```mermaid

flowchart TB
    %% Clients
    subgraph Clients
        C1[Client 1]
        C2[Client 2]
        C3[Client 3]
    end

    %% Entry Layer
    LB[Load Balancer]
    SS[Spring Security]

    C1 -->|Request| LB
    C2 -->|Request| LB
    C3 -->|Request| LB

    LB --> SS

    %% Application Layer
    subgraph Application["Monolithic Application - Multiple Instances"]
        WS1[Web Server 1]
        WS2[Web Server 2]
        WS3[Web Server 3]
    end

    SS --> WS1
    SS --> WS2
    SS --> WS3

    %% Cache Layer
    subgraph Cache["Caching Layer - Redis"]
        R1[(Redis Server 1)]
        R2[(Redis Server 2)]
    end

    WS1 <-->|Read / Write| R1
    WS2 <-->|Read / Write| R1
    WS3 <-->|Read / Write| R2

    %% Database Layer
    subgraph Database["Database Layer"]
        DB[(Primary Database)]
        Replica[(Read Replica)]
    end

    WS1 -->|Write| DB
    WS2 -->|Write| DB
    WS3 -->|Write| DB

    WS1 -->|Read| Replica
    WS2 -->|Read| Replica
    WS3 -->|Read| Replica

    DB -->|Replication| Replica

    %% External Providers
    subgraph Providers["External Providers"]
        M1[Provider Integration 1]
        M2[Provider Integration 2]
        HAPI[Hotel Provider API]
        FAPI[Flight Provider API]
    end

    WS1 --> M1
    WS2 --> M2
    WS3 --> M1

    M1 --> HAPI
    M1 --> FAPI
    M2 --> HAPI
    M2 --> FAPI

```

## Booking management 
The booking feature provides customer-scoped operations for book hotel, book flight, get booking details, cancel booking, get booking history and  SMS or Email Confirmation booking. This section documents its REST contracts, validation rules, request flows, and persistence behavior. 

### DataBase Architecture  
The Booking module is modeled around book as the main business resource.  

```mermaid
erDiagram

    users {
        int user_id PK
        varchar user_name
        varchar user_phone_number
        varchar user_email
        int user_age
        boolean user_gender
        uuid user_type_id FK
    }

    user_type {
        uuid user_type_id PK
        varchar user_type_name
    }

    booking_hotel {
        uuid booking_hotel_id PK
        int user_id FK
        uuid hotel_id
        varchar hotel_name
        int hotel_rooms
        date booking_date
        date start_date
        date end_date
        varchar hotel_country
        int number_of_adults
        int number_of_children
        decimal booking_hotel_total_price
    }

    user_booking_flying {
        uuid user_booking_flying_id PK
        int user_id FK
        uuid booking_flying_id FK
    }

    booking_flying {
        uuid booking_flying_id PK
        uuid flying_id
        varchar flying_name
        date start_date
        date end_date
        varchar to_country
        varchar from_country
        int number_of_adults
        int number_of_children
        varchar type_going
        decimal booking_flying_price
    }

    user_type ||--o{ users : has
    users ||--o{ booking_hotel : makes
    users ||--o{ user_booking_flying : makes
    booking_flying ||--o{ user_booking_flying : belongs_to

```

### 1.Book Hotel 

#### flow chart 

```mermaid
flowchart TD
  A[write booking's details] -->B{Is details right ?}

B -- No --> C[throw exceptoin Action input is not valid ]
B -- Yes --> D[search about hotels]
D --> E[Show hotels to customer]
E --> F[select && confirm booking]
F --> G[write customer's data]
G --> H[payment process]
H --> J[save in DB]
J --> K[return Booking_hotel]
```

#### sequence 

```mermaid
    sequenceDiagram
    actor  A as client
    participant BC as BookingController
    participant BS as BookingService
    participant BR as BookingRepo 
    participant C as cashing

    A ->>BC: POST /api/v1/booking
    A ->>BC: Book(bookingHotel)

    BC->>BS: bookHotel(bookingHotel) 
    BS ->> C: checkFromBooking 
    C -->> BS:  
    BS -->> A :if booking not found throw rescoureNotFoundException
    
    BS->>BR: saveBooking(bookingHotel)

    BR-->>BS: Optional(bookingHotel)
    BS-->>BC: bookingHotel
    BC-->>A: bookingHotelResponse

    Note over A,BC: HTTP 201 CREATED
```
        
#### Pseudocode 

```text
    FUNCTION bookHotel(BookingHotel)
        BookingHotel bookingHotel = BookingHotelRepository.save(BookingHotel);
         RETURN bookingHotel
    END
```

### 2.Booking History 

#### flow chart 


```mermaid
flowchart TD
    A([Start]) --> B[Log in]
    B --> C{Is customer exists?}

    C -->|No| D[Throw ResourceNotFound Customer not found]
    C -->|Yes| E[Return at least 100 booking hotels]

    style A stroke:#ff3333,stroke-width:2px
    style D color:#ff3333,stroke:#ff3333
```

#### sequence  

```mermaid 
sequenceDiagram
    actor  A as client
    participant BC as BookingController
    participant BS as BookingService
    participant BR as BookingRepo 

    A ->>BC: POST /api/v1/booking
    A ->>BC: getBookingByCustimerId(bookingHotel)

    BC->>BS: getBookingByCustomerId(bookingHotel) 
    
    
    BS->>BR: findBookingByCustomerId(bookingHotel)
    alt custmer found 
      BR-->>BS: List<bookingHotel>
      BS-->>BC: List<bookingHotel>
      BC-->>A: bookingHotelResponse 
    else customer not found
      BR -->> BS:  
      BS -->> BC: throw ResourceNotFoundException 
      BC -->> A : the cumstmer not found 
    end
    
    
    
    Note over A,BC: HTTP 200
    Note over A,BC: HTTP 404 Not Found 
```         

#### Pseudocode 

```mermaid 
FUNCTION getBookingByCustomerId(int CustomerId) 
  List<BookingHotel> bookingHotels = bookingHotelRepo.getBookingById(CustomerId).orThorw(new ResourceNotFoundExceptoin()); 
  RETURN bookingHotels;
end
```
