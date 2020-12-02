# `GET /users/new`
* Renders `signup.pug`
* form action: `/users/new`
* form method `POST'

# `POST /users/new`
* creates a new user
* logs user in
* redirects to `/`


# `GET /login`
* Renders `login.pug`
* form action `/login`
* form method `POST'

# `POST /login`
* logs user in
* redirects to `/`

# `GET /`
* Renders `index.pug`
* **template variables needed: user, articles (array of articles from followed users)**


