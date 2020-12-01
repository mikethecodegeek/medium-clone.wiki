# `/login`

Log in Page

## API Routes Used
* `POST /api/session`

# `/signup`

Sign Up page

## API Routes Used
* `POST /api/users`

# `/articles/:id`

Authentication required to access

Navigation bar, details for specified article, article edit form, article delete button, article like/unlike button, article comment section

## API Routes Used
* `GET /api/articles`
* `POST /api/articles`
* `GET /api/articles/new`
* `POST /api/articles/new`
* `GET /api/articles/edit`
* `POST /api/articles/edit`
* `POST /api/articles/:id/likes`
* `DELETE /api/articles/:id/likes`
* `POST /api/articles/:id/comments`
* `DELETE /api/articles/:id/comments`
* `PUT /api/articles/:id`
* `DELETE /api/articles/:id`


# `/users/:id`

Authentication required to access

Navigation bar, details for specific user, article edit form, article delete button, article like/unlike button, article comment section
## API Routes Used
* `GET /api//users/:id`