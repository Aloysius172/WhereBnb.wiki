# **Backend Routes**

## HTML 
* `GET /` - `StaticPagesController#root`

## API Endpoints
## `users`
* `GET /api/users` - User Index
* `GET /api/users/:userId` - User (show) profile
* `POST /api/users` - Sign Up
* `PATCH /api/user/:userId` - Edit profile information

## `session`
* `POST /api/session` - Sign in 
* `DELETE /api/session` - Sign out

## `listings`
* `GET /api/listings` - Listings index(filterable by search)
* `GET /api/listings/:listingId` - Listing

## `reviews`
* `GET /api/reviews/` - Index of reviews 
* `POST /api/reviews` - post a review
* `PATCH /api/reviews/:reviewId` - Edit Review
* `DELETE /api/reviews/:reviewId` - Delete review