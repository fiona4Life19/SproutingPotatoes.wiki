
## ```Users```
* ```GET /api/users``` - returns the user information of displayed reviews 
* ```POST /api/users``` - sign up

## ```Session```
* ```POST /api/session``` - login
* ```DELETE /api/session``` - logout

## ```User Reviews```
* ```GET /api/reviews``` - returns relevant reviews (filtered by data/params)
* ```GET /api/reviews/:id``` - returns review
* ```POST /api/reviews``` - creates a review
* ```PATCH /api/reviews/:id``` - edit a review
* ```DELETE /api/reviews/:id``` - remove a review

## ```Profile``` 
* ```GET /api/profile``` - gets a user profile
* ```POST /api/profile``` - creates a user profile
* ```PATCH /api/profile``` - updates a user profile


## ```Static Pages```
* ```GET / StaticPagesController#root```