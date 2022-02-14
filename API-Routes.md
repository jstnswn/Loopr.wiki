# Images
* A logged in user can dynamically get, add, edit, and delete their own images without reloading the page.
  * GET /api/images/public
  * GET /api/images/users/current
  * POST /api/images/users/current
  * PATCH /api/images/:imageId
  * DELETE /api/images/:imageId

# Albums
* A logged in user can dynamically get, add, edit, and delete their own albums that will contain images without reloading the page.
  * GET /api/albums/users/current
  * POST /api/albums/users/current
  * PATCH /api/albums/:albumId
  * DELETE /api/albums/:albumId

#Favorites
* A logged in user can dynamically favorites and unfavorite images.
  * GET /api/favorites/images/users/current
  * POST /api/favorites/images/users/current
  * DELETE /api/favorites/images/users/current
