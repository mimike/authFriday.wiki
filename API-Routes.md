Home page
* Nav bar component
  -  Search bar
* Displays a row of bathrooms snippets

Feed page
* Nav bar component
  -  Search bar

* shows list of bathrooms
* shows a map

Bathroom page
* Nav bar component
  -  Search bar

* Pictures of bathroom
* Title of bathroom and location
* Description
* Amenities
* Reviews
* Reservation


# `API Routes`

## Bathroom Route
   - `/bathroom`
    - **GET** getting a list of bathrooms
    - **POST** create a new bathroom

  - `/bathroom/:id`
    - **GET** get description
    - **PATCH** edit a bathroom
    - **DELETE** delete a bathroom

## Review Route
  - `/review`
    - **GET** getting reviews
  - `/review/:id`
    - **GET** get a single review
    - **PATCH** edit a review
    - **DELETE** delete a review


## Reservation Route
  - `/reservation`
    - **GET** get ALL reservations
    - **POST** post a reservation

  - `/reservation/:id`
    - **GET** get a single reservation
    - **DELETE** delete a single reservation

<!-- ## Map Route (Bonus)
 - `/map`
  - **GET** get live interactive google map -->
