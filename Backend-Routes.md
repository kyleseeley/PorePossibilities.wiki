This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Auth/Users
* POST /login
* POST /signup
* GET /logout

# User Routes
* GET /users
* GET /users/:userId
* GET /users/:userId/reviews

# Services Routes
* GET /services
* GET /services/:serviceId
* POST /services
* PUT /services/:serviceId
* DELETE /services/:serviceId

# Appointments Routes
* GET /appointments
* GET /appointments/:appointmentId
* GET /appointments/:userId
* GET /appointments/:staffId
* POST /appointments
* PUT /appointments/:appointmentId
* DELETE /appointments/:appointmentId

# Reviews Routes
* PUT /reviews/:reviewId
* DELETE /reviews/:reviewId
* GET /reviews/:reviewId

# BlogPosts Routes
* GET /blogposts
* GET /blogpost/:blogpostId
* POST /blogpost
* PUT /blogpost/:blogpostId
* DELETE /blogpost

# Employee Routes
* GET /employees
* GET /employees/:employeeId
* GET /:employeeId/appointments
* POST /employees
* PUT /employees/:employeeId
* DELETE /employees/:employeeId

# Images Routes
* GET /images
* GET /images/:imageId
* POST /images/:imageId
* PUT /images/:imageId
* DELETE /images/:imageId

# Company Routes
* GET /companies
* GET /companies/:companyId
* POST /companies
* PUT /companies/:companyId
* DELETE /companies/:companyId
* GET /companies/:companyId/reviews
* POST /companies/:companyId/reviews
