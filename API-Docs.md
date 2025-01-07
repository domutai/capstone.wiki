# Features List / MVP

## The List (Capstone VIP Table App)

### Clubs

Users should be able to view all clubs.

Owners should be able to create a club.

Owners should be able to update their club(s).

Owners should be able to delete their club(s).

### Reviews

Users should be able to view all reviews on a club.

Users should be able to create a review for a club.

Users should be able to update their review for a club.

Users should be able to delete their review from a club.

### Bookings

Users should be able to view all their bookings.

Users should be able to create a booking.

Users should be able to update their booking(s).

Users should be able to cancel/delete their booking(s).

### Tables

Users should be able to view all tables for a club.

Owners should be able to create tables for their club.

Owners should be able to update tables in their club(s).

Owners should be able to delete tables in their club(s).

***


# ENDPOINTS

### Clubs

GET /api/clubs – View all clubs.

GET /api/clubs/:id – View details of a specific club.

POST /api/clubs – Owners create a club.

PUT /api/clubs/:id – Owners update their club.

DELETE /api/clubs/:id – Owners delete their club.

### Reviews

GET /api/reviews/club/:club_id – View all reviews for a club.

POST /api/reviews – Create a review for a club.

PUT /api/reviews/:id – Update a review for a club.

DELETE /api/reviews/:id – Delete a review for a club.

### Bookings

GET /api/bookings/user/:user_id – View all bookings for a user.

POST /api/bookings – Create a booking.

PUT /api/bookings/:id – Update a booking.

DELETE /api/bookings/:id – Cancel/delete a booking.

### Tables

GET /api/tables/club/:club_id – View all tables for a club.

GET /api/tables/:id – View details of a specific table.

POST /api/tables – Owners create tables for their club.

PUT /api/tables/:id – Owners update their table.

DELETE /api/tables/:id – Owners delete their table.


***
# User Stories: 4 MVP Features

## 1. Clubs
### 1.1 GET /api/clubs – View All Clubs
* REQ: No body.
* RES:
json
[
  {
    "id": 1,
    "name": "The Velvet Room",
    "location": "123 Club St",
    "description": "An exclusive VIP lounge.",
    "main_image_url": "https://example.com/image.jpg",
    "table_map_url": "https://example.com/table-map.jpg"
  }
]

### 1.2 GET /api/clubs/:id – View a Specific Club
* REQ: No body.
* RES:
json
{
  "id": 1,
  "name": "The Velvet Room",
  "location": "123 Club St",
  "description": "An exclusive VIP lounge.",
  "main_image_url": "https://example.com/image.jpg",
  "table_map_url": "https://example.com/table-map.jpg"
}

### 1.3 POST /api/clubs – Create a New Club
* REQ:
json
{
  "owner_id": 1,
  "name": "The Velvet Room",
  "location": "123 Club St",
  "description": "An exclusive VIP lounge.",
  "main_image_url": "https://example.com/image.jpg",
  "table_map_url": "https://example.com/table-map.jpg"
}

* RES:
json
{
  "id": 1,
  "owner_id": 1,
  "name": "The Velvet Room",
  "location": "123 Club St",
  "description": "An exclusive VIP lounge.",
  "main_image_url": "https://example.com/image.jpg",
  "table_map_url": "https://example.com/table-map.jpg"
}

### 1.4 PUT /api/clubs/:id – Update a Club

* REQ:
json
{
  "name": "Updated Club Name",
  "location": "456 Updated St",
  "description": "Updated description"
}

* RES:
json
{
  "id": 1,
  "owner_id": 1,
  "name": "Updated Club Name",
  "location": "456 Updated St",
  "description": "Updated description"
}

### 1.5 DELETE /api/clubs/:id – Delete a Club

* REQ: No body.

* RES:
json
{
  "message": "Club deleted successfully."
}

## 2. Reviews

### 2.1 GET /api/reviews/club/:club_id – View All Reviews for a Club

* REQ: No body.

* RES:
json
[
  {
    "id": 1,
    "user_id": 1,
    "rating": 5,
    "review_text": "Amazing atmosphere!",
    "created_at": "2025-01-05T10:00:00Z"
  }
]

### 2.2 POST /api/reviews – Create a Review

* REQ:
json
{
  "user_id": 1,
  "club_id": 2,
  "rating": 5,
  "review_text": "Great club!"
}

* RES:
json
{
  "id": 1,
  "user_id": 1,
  "club_id": 2,
  "rating": 5,
  "review_text": "Great club!"
}

### 2.3 PUT /api/reviews/:id – Update a Review

* REQ:
json
{
  "rating": 4,
  "review_text": "Updated review text."
}

* RES:
json
{
  "id": 1,
  "user_id": 1,
  "club_id": 2,
  "rating": 4,
  "review_text": "Updated review text."
}

### 2.4 DELETE /api/reviews/:id – Delete a Review

* REQ: No body.

* RES:
json
{
  "message": "Review deleted successfully."
}

## 3. Bookings

### 3.1 GET /api/bookings/user/:user_id – View All Bookings for a User

* REQ: No body.

* RES:
json
[
  {
    "id": 1,
    "table_id": 3,
    "booking_date": "2025-01-10",
    "booking_time": "20:00:00",
    "status": "confirmed"
  }
]

### 3.2 POST /api/bookings – Create a New Booking

* REQ: 
json
{
  "user_id": 1,
  "table_id": 3,
  "booking_date": "2025-01-10",
  "booking_time": "20:00:00"
}

* RES:
json
{
  "id": 1,
  "user_id": 1,
  "table_id": 3,
  "booking_date": "2025-01-10",
  "booking_time": "20:00:00",
  "status": "pending"
}

### 3.3 PUT /api/bookings/:id – Update a Booking

* REQ: 
json
{
  "booking_date": "2025-01-11",
  "booking_time": "21:00:00"
}

* RES:
json
{
  "id": 1,
  "user_id": 1,
  "table_id": 3,
  "booking_date": "2025-01-11",
  "booking_time": "21:00:00",
  "status": "pending"
}

### 3.4 DELETE /api/bookings/:id – Cancel a Booking

* REQ: No body.

* RES:
json
{
  "message": "Booking cancelled successfully."
}

## 4. Tables

### 4.1 GET /api/tables/club/:club_id – View All Tables for a Club

* REQ: No body.

* RES:
json
[
  {
    "id": 1,
    "table_name": "VIP Table 1",
    "price": 500.00,
    "capacity": 4,
    "image_url": "https://example.com/table1.jpg"
  }
]

### 4.2 GET /api/tables/:id – View a Specific Table

* REQ: No body.

* RES:
json
{
  "id": 1,
  "table_name": "VIP Table 1",
  "price": 500.00,
  "capacity": 4,
  "image_url": "https://example.com/table1.jpg"
}

### 4.3 POST /api/tables – Create a New Table

* REQ:
json
{
  "club_id": 1,
  "table_name": "VIP Table 1",
  "price": 500.00,
  "capacity": 4,
  "image_url": "https://example.com/table1.jpg"
}

* RES:
json
{
  "id": 1,
  "club_id": 1,
  "table_name": "VIP Table 1",
  "price": 500.00,
  "capacity": 4,
  "image_url": "https://example.com/table1.jpg"
}

### 4.4 PUT /api/tables/:id – Update a Table

* REQ:
json
{
  "price": 600.00,
  "capacity": 6
}

* RES:
json
{
  "id": 1,
  "club_id": 1,
  "table_name": "VIP Table 1",
  "price": 600.00,
  "capacity": 6,
  "image_url": "https://example.com/table1.jpg"
}

### 4.5 DELETE /api/tables/:id – Delete a Table

* REQ: No body.

* RES:
json
{
  "message": "Table deleted successfully."
}
