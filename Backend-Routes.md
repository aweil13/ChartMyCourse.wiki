# Backend Routes
## HTML
* GET StaticPagesController#root

## Users
* GET /api/users - returns user information such as courses created and friends.
* GET /api/users/:id - returns information for a specific user, courses created, friends list.
* POST /api/users - sign up for ChartMyCourse!

## Session
* POST /api/session - sign in
* DELETE /api/session - log out

## Courses
* GET /api/courses - returns courses sorted by location(City?)
* GET /api/courses/:id - returns a specific course
* POST /api/courses - creates a course, maybe is nested in users?

## Comments
* GET /api/comments - returns comments under a specific course (possibly nested in courses routes?)
* GET /api/comments/:id - returns comment
* POST /api/comments - logged in users can create a comment
* PATCH /api/comments/:id - logged in users can edit their comments
* DELETE /api/comments/:id- logged in users can delete their comments

## Friends
* GET /api/friends - returns logged in users friends list
* POST /api/friends - add a user as a friend
