# API Specification

Documentation tends to be a pain, but it's way worse to try working with an undocumented API. Once cloned, __don't abandon this section.__ You'll thank yourself later :)

First revision details: 

* Registration steps will be updated, it's obvious that leaving this endpoint open would be dumb.
* On the first time usage you won't be able to register an admin role. You will need to remove the superuser authentication middleware on `PUT /users/:id` to update the first user's role for ADMIN access (remember to change it back)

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

| VERB | Route | Description | Details
|---|---|--- | ---
| GET | /roles| ADMIN | **Get** a list of all the roles | [[link|GET-users-all]]
| POST | /roles | ADMIN | **Create** a new role  | [[link|GET-users-me]]
| DELETE | /roles/:name | ADMIN | **Destroy** a role | [[link|GET-users-:id]]