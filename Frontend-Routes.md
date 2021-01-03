User-facing routes

## `/login`

Log In Page

### API Routes Used

- [`POST /api/session`](./API-Documentation#sign-up)

## `/signup`

Sign Up page

### API Routes Used

- [`POST /api/users`](./API-Documentation#sign-up)

## `/home`

Navigation bar (Home link, my workshop link, furniture drop down, search bar, log in state button), list of furniture types with images.

### Routes Used

- [`GET /furnituretype/:id`](./API-Documentation#retrieve-all-chirps)

## `/projects`

Navigation bar, details for specified furniture, review edit form, review
delete button, review rating button

### Routes Used

- [`GET /projects`](./API-Documentation#retrieve-a-single-chirp)

## `/projects/:id`

- [`GET /projects/:id`](./API-Documentation#retrieve-a-single-chirp)

Authentication required to access

- [`POST /projects/:id/review`](./API-Documentation#retrieve-a-single-chirp)
- [`DELETE /projects/:id/review`](./API-Documentation#retrieve-a-single-chirp)
- [`PUT /projects/:id/review`](./API-Documentation#retrieve-a-single-chirp)
- [`POST /projects/:id/rating`](./API-Documentation#retrieve-a-single-chirp)
- [`DELETE /projects/:id/rating`](./API-Documentation#retrieve-a-single-chirp)
- [`PUT /projects/:id/rating`](./API-Documentation#retrieve-a-single-chirp)


## `/workshop`

Authentication required to access

- [`GET /workshop/:id`](./API-Documentation#retrieve-a-single-chirp)
- [`GET /projects/rating/:id`](./API-Documentation#retrieve-a-single-chirp)
- [`GET /projects/review/:id`](./API-Documentation#retrieve-a-single-chirp)
- [`GET /projects/status/:id`](./API-Documentation#retrieve-a-single-chirp)
