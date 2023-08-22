# Booking API Documentation

This documentation provides details about the Booking API endpoints for managing bookings.

## Get All Bookings
### URL: `GET api/Booking/GetAllBooking`
Gets all bookings. Only accessible by administrators.

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Booking by ID
### URL: `GET api/Booking/GetBooking/{Id}`
Gets a booking by its ID. Only accessible by administrators.

#### Parameters
- `Id` (string): Booking ID

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Get Bookings by User ID
### URL: `GET api/Booking/GetBookingByUserId/{Id}`
Gets all bookings by user ID. Accessible by administrators and users.

#### Parameters
- `Id` (string): User ID

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Create Booking
### URL: `POST api/Booking/CreateBooking`
Creates a new booking. Accessible by administrators and users.

#### Request Body
- `model` (BookingCreateDTO): Booking creation data

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Reject Booking
### URL: `PUT api/Booking/RejectBooking`
Rejects or deletes a booking from admin. Only accessible by administrators.

#### Parameters
- `id` (string): Booking ID

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Accept Booking
### URL: `PUT api/Booking/AcceptBooking`
Accepts a booking. Only accessible by administrators.

#### Parameters
- `id` (string): Booking ID

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Update Booking
### URL: `PUT api/Booking/UpdateBooking`
Updates an existing booking. Accessible by administrators and users.

#### Request Body
- `model` (BookingUpdateDTO): Booking update data

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

## Delete Booking
### URL: `DELETE api/Booking/DeleteBooking/{Id}`
Deletes a booking by its ID. Accessible by administrators and users.

#### Parameters
- `Id` (string): Booking ID

#### Response
- Status Code: `{Status Code}`
- Body: `{Response Data}`

---

## Data Transfer Objects (DTOs)

### BookingCreateDTO
- `StartDate` (DateTime): Start date of the booking
- `UserId` (string): ID of the user making the booking
- `TableId` (string): ID of the table for the booking

### BookingGetDTO
- `Id` (Guid): ID of the booking
- `StartDate` (DateTime): Start date of the booking
- `IsConfirmed` (bool): Indicates if the booking is confirmed
- `UserId` (string): ID of the user making the booking
- `TableId` (Guid): ID of the table for the booking

### BookingUpdateDTO
- `BookingId` (string): ID of the booking to update
- `StartDate` (DateTime): New start date of the booking
- `TableId` (string): New ID of the table for the booking

## Response\<T\> Class

Represents a generic response object returned by API endpoints.

### Properties

- `Data` (T): The data payload of the response.
- `StatusCode` (int): The HTTP status code of the response.

#### Example

```json
{
  "Data": { ... },  // The actual response data
  "StatusCode": 200  // The HTTP status code
}
