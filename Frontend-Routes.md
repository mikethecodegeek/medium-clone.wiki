# `GET /users/new`
* render `signup.pug`
* form method and action: `POST /users/new`

# `POST /users/new`
* create new user
* log user in
* redirect to `/`


# `GET /login`
* render `login.pug`
* form method and action `POST /login`

# `POST /login`
* log user in
* redirect to `/`

# `GET /`
* render `index.pug`
* **template variables needed: user, articles (array of articles from followed users)**

# `GET /articles`
* create new article
* redirect to `articles/articleId` (where articleId = newly created post)

# `GET /articles/:id`
* render `article.pug`
* **template variables needed: article (including comments)**


