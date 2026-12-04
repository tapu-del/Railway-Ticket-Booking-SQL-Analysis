# Railway-Ticket-Booking-SQL-Analysis

## Project Overview
This is a standalone SQL project analyzing a railway ticket booking system using PostgreSQL (pgAdmin). It demonstrates core SQL skills including database design, foreign keys, multi-table JOINs, aggregations, and filtering.

## Database Schema
The database consists of three tables:
1. `trains` (train_id, train_name, source_station, destination_station, departure_time, arrival_time)
2. `passengers` (passenger_id, passenger_name, age, gender, train_id, booking_date)
3. `bookings` (booking_id, passenger_id, train_id, booking_status, fare)

## Business Questions & Queries

### 1. Which train has the most bookings?
```sql
SELECT t.train_name, COUNT(b.booking_id) AS total_bookings
FROM bookings b
JOIN trains t ON b.train_id = t.train_id
GROUP BY t.train_name
ORDER BY total_bookings DESC;
2. How much total fare was collected from confirmed bookings only?
sql
SELECT SUM(fare) AS total_confirmed_fare
FROM bookings
WHERE booking_status = 'Confirmed';
3. How many bookings are Cancelled vs Confirmed vs Waiting?
sql
SELECT booking_status, COUNT(*) AS total
FROM bookings
GROUP BY booking_status;
4. Which passenger spent the most money?
sql
SELECT p.passenger_name, SUM(b.fare) AS total_spent
FROM bookings b
JOIN passengers p ON b.passenger_id = p.passenger_id
GROUP BY p.passenger_name
ORDER BY total_spent DESC
LIMIT 1;
5. Which trains have zero bookings?
sql
SELECT t.train_name
FROM trains t
LEFT JOIN bookings b ON t.train_id = b.train_id
WHERE b.booking_id IS NULL;
(Result: Vande Bharat has zero bookings)
Reply **DONE** when you have created the files and uploaded them to GitHub! 

Then we are finished with this project. You can rest! 💪
