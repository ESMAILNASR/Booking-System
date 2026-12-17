# Booking-System
A Booking Web Application is an online platform that allows users to search and reserve services such as hotels and flights services. 

## System analysis 

### 1-Function requirement  
# 1-Booking hotel 
# 2-Booking flying 
# 3-search hotel in external API 
# 4-filter booking 

### 2-Non-Function requirement 
# 1-the system should be able to handle process a certain hundreds with a second 
# 2-the system shall have an uptime of 99.9% munually (because different countries's time around world)
# 3-the system shall support up 1,200 price search per seconds 

## System design 


## Booking management 
The booking feature provides customer-scoped operations for book hotel, book flight, get booking details, cancel booking, get booking history and  SMS or Email Confirmation booking. This section documents its REST contracts, validation rules, request flows, and persistence behavior. 

### Architecture Overview 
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

B -- No --> C[throw exceptoin("Action input is not valid")]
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
    actor Actor
    participant BC as BookingController
    participant BS as BookingService
    participant BR as BookingRepo

    Actor->>BC: POST /api/v1/booking
    Actor->>BC: Book(bookingHotel)

    BC->>BS: bookHotel(bookingHotel)
    BS->>BR: saveBooking(bookingHotel)

    BR-->>BS: Optional(bookingHotel)
    BS-->>BC: bookingHotel
    BC-->>Actor: bookingHotelResponse

    Note over Actor,BC: HTTP 201 CREATED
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

    C -->|No| D[Throw ResourceNotFound<br/>"Customer not found"]
    C -->|Yes| E[Return at least 100 booking hotels]

    style A stroke:#ff3333,stroke-width:2px
    style D color:#ff3333,stroke:#ff3333
```

#### sequence 

