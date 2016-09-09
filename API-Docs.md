Documentation tends to be a pain, but it's way worse to try working with an undocumented API. Once cloned, __don't abandon this section.__ You'll thank yourself later :)

## Authentication

The usage of JSON Web Tokens is handled with [passport-jwt strategy](https://github.com/themikenicholson/passport-jwt). Why this authentication method? Mostly because it's a nice stateless implementation, simplicity & personal stubbornness maybe. I enjoy discussing this subject, email or reach out to [@fdoxyz](https://twitter.com/fdoxyz)

Access control is managed with roles in the DB. That logic is handled by middleware in `config/passport.js` and is intended to be as decoupled as possible from the rest of the code. An authorization header with the token is required for endpoints with non 'PUBLIC' access control rules. Example: `Authorization: JWT eyJ0e...eUfwsSw`.

## How it works

'USER' is the default role and is set to users when they are first registered. __No database lookup is made if a valid JWT is included for 'USER' endpoints__.

For __superuser__ ('ADMIN') or other role based restrictions that require a higher level of verification (besides knowing that the user exists or existed recently enough) the middleware makes a database verification. In these cases the decoded user from the database will be set in `req.user`, as in other familiar PassportJS strategies.

__First revision notes:__

* Considering modifications on registration process (open endpoints, red flag).
* The first time setting up you won't be able to register a user with admin role. Remove the superuser middleware restriction on `PUT /users/:id` to update at least one user as ADMIN and __remember to secure it back afterwards__.

***

### Auth/Registration

| VERB | Route | Auth Role | Description | Details
|---|---|--- | --- | ---
| POST | /auth/register | PUBLIC | **Create** new user with **email** authentication | [[link|POST--auth-register]]
| POST | /auth/email | PUBLIC | **Request** the access token necessary for working with the API (login with *email*) | [[link|POST--auth-email]]
| POST | /auth/refresh | USER | **Request** a new access token using an existing & valid one. This is not definite yet, __just a first version__ of this idea | [[link|POST--auth-refresh]]

### Users

| VERB | Route | Auth Role | Description | Details
|---|---|--- | --- | ---
| GET | /users| ADMIN | **Get** a list of all the users | [[link|GET-users-all]]
| GET | /users/me | USER | **Get** the authenticated user's data | [[link|GET-users-me]]
| GET | /users/:id | USER | **Get** a user's data by id | [[link|GET-users-:id]]
| PUT | /users/me | USER | **Update** the authenticated user's data | [[link|PUT-users-me]]
| PUT | /users/:id | ADMIN | **Update** a user's data by id | [[link|PUT-users-:id]]
| DELETE | /users/me | USER | **Destroy** the authenticated user | [[link|DELETE-users-me]]
| DELETE | /users/:id | ADMIN | **Destroy** a user by id | [[link|DELETE-users-:id]]

### Roles

__Note:__ To assign roles use `PUT /users/:id`.

| VERB | Route | Auth Role | Description | Details
|---|---|--- | --- | ---
| GET | /roles| ADMIN | **Get** a list of all the roles | [[link|GET-roles]]
| POST | /roles | ADMIN | **Create** a new role  | [[link|POST-roles]]
| DELETE | /roles/:name | ADMIN | **Destroy** a role | [[link|DELETE-roles-:name]]