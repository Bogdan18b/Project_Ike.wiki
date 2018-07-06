## Frontend Routes
* / - homepage, search, show businesses
* /login
* /signup
* /biz/:businessId - show business
* /biz/:businessId/addReview
* /addReview/:id/edit
## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - login
* DELETE /api/session - logout
### businesses
* GET /api/businesses - show all businesses 
* GET /api/businesses/:id - show a business
### reviews
* GET /api/reviews - returns relevant reviews 
* GET /api/reviews/:id - returns a review
* POST /api/reviews - creates a review
* PATCH /api/reviews/:id - edit a review
* DELETE /api/reviews/:id - remove a review
