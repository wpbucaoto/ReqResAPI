# ReqResAPI

Postman tests for the user endpoints of [ReqRes](https://reqres.in), a hosted practice API.

The collection is in `REQRES.postman_collection.json`.

## Setup

1. In Postman, choose **Import** and select the JSON file.
2. Get a free API key at <https://app.reqres.in>.
3. Add an `x-api-key` header with your key to the requests (for example under the collection's **Authorization** tab, type *API Key*). The collection does not include one.
4. Run the collection with the Collection Runner.

The base URL is set by the `base_url` collection variable (default `https://reqres.in`).

### Command line (Newman)

The API key header must be saved in the collection, or passed through an environment or script that adds it. After adding it as above, re-export the collection and run:

```bash
npx newman run REQRES.postman_collection.json
```

Don't commit a collection that contains your key.

## Test cases

### Positive

| Request | Method and path | Checks |
|---|---|---|
| Single User Existing ID | `GET /api/users/2` | 200; ID, email, name and avatar match |
| List of Users | `GET /api/users/?page=2` | 200; `data` is an array; `page` is 2 |
| Create User | `POST /api/users/?name=morpheus&job=leader` | 201; JSON with `name`, `job`, `id`, `createdAt` |

### Negative

| Request | Method and path | Expected |
|---|---|---|
| Single User Non-Existing ID | `GET /api/users/0` | 404 |
| Single User Existing ID with Special Character | `GET /api/users/2*` | 404 |
| List of Users but missing page | `GET /api/users/?page=` | 404 |
| List of Users invalid page | `GET /api/users/?page=100` | 404 |
| Create User Missing Params | `POST /api/users` | 400 |

The negative cases describe the behavior the tests expect, which may differ from what ReqRes actually returns.
