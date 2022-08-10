# **Backend Routes**

## HTML 
* `GET /` - `StaticPagesController#root`

## API Endpoints
## users
* `GET /api/users` - User Index
* `GET /api/users/:id` - User (show) profile
* `POST /api/users` - Sign Up
* `PATCH /api/user/:id` - Edit profile information

## session
* `POST /api/session` - Sign in 
* `DELETE /api/session` - Sign out

## listings
* `GET /api/listings` - Listings index(filterable by search)
* `GET /api/listings/:id` - Listing

## reviews
* `POST /api/reviews` -