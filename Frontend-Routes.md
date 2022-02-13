## /login
This page displays a login form with email and password requirement

```
GET /login
POST /login
```

## /signup
This page displays a signup form with username, email, password, and confirm password required

```
GET /signup
POST /signup
```

## /
This page displays the splash page or user dashboard. 

If user is not logged in, they will be redirected to the splash page and they will see see a navigation options for "Explore", "Sign Up", and "Log In". Logged-in users will be redirected to /dashboard/photostream, and the navigation options will include "Explore", "Dashboard", and upload photo icon, and a profile button.

```
GET /
```

## /dashboard

Route accessible for only logged-in users. 

### /dashboard/photostream

```
GET /dashboard/photostream
```

Users can view, post, edit, and delete their own images from this route.

### API Routes on /dashboard/photostream
* GET /api/images/public
* GET /api/images/users/current
* POST /api/images/users/current
* PATCH /api/images/:imageId
* DELETE /api/images/:imageId

### /dashboard/albums

```
GET /dashboard/albums
```

Users can view, post, edit, and delete their own albums from this route.

### API Routes on /dashboard/albums
* GET /api/albums/users/current
* POST /api/albums/users/current
* PATCH /api/albums/:albumId
* DELETE /api/albums/:albumId

### /dashboard/favorites

```
GET /dashboard/albums
```

Users can view and unfavorite favorited images.

### API Routes on /dashboard/favorites
* GET /api/favorites/images/users/current
* DELETE /api/favorites/images/users/current

## /explore

```
GET /explore
```

Both logged in and non-logged in users can view public-facing images from all users. Logged in users can favorite and unfavorite images.

### API Routes on /dashboard/favorites
* POST /api/favorites/images/users/current
* DELETE /api/favorites/images/users/current





