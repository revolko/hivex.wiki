This page explains how to use Hivex API.

## /users
User management.

First login flow:
1. Register using email
2. Login using link from the email (sent by Hivex)
3. (Optional) set password in settings

### POST /users/register
Register a new user using email address.

```bash
curl -X POST http://hivex.revolko.com/api/v1/users/register \
--header "Content-Type: application/x-www-form-urlencoded" \
--data "user[email]=test@example.com"
```

The request triggers a login email.

### GET /users/log-in/:token
A log-in email contains a log-in link: `http://hivex.revolko.com/api/v1/users/log-in/<token>`. Users can log in by clicking the link or by sending the request.

```bash
curl http://hivex.revolko.com/api/v1/users/log-in/generated-token \
--header "Accept: application/json"
```

The response is the JWT token. This token must be saved by user. It will be used to authenticate and authorize the user for other actions.

### PUT /users/settings
After log in (obtaining JWT token) user can set/update their password.

```bash
curl -X PUT http://hivex.revolko.com/api/v1/users/settings \
--header "Content-Type: application/x-www-form-urlencoded" \
--header "Authorization: Bearer <JWT token>" \
--data "action=update_password&user[password]=MyNewPassw0rd&user[password_confirmation]=MyNewPassw0rd"
```

Similarly an email address can be updated as well.

```bash
curl -X PUT http://hivex.revolko.com/api/v1/users/settings \
--header "Content-Type: application/x-www-form-urlencoded" \
--header "Authorization: Bearer <JWT token>" \
--data "action=update_email&user[email]=new.email@example.com"
```

However, the new email address must be confirmed.

### GET /users/settings/confirm-email/:token
Upon requesting the change, the new email address receives an email with the confirmation link: `http://hivex.revolko.com/api/v1/users/settings/confirm-email/<token>`. The confirmation can be done by issuing the request (for now the clicking does not work as the API must authorize a user).

```bash
curl http://hivex.revolko.com/api/v1/users/settings/confirm-email/generated-token \
--header "Authorization: Bearer <JWT token>"
```

### POST /users/log-in
If a user is registered they can login using the `magic link` method.

```bash
curl -X POST http://hivex.revolko.com/api/v1/users/log-in \
--header "Content-Type: application/x-www-form-urlencoded" \
--data "user[email]=test@example.com"
```

This request triggers an email with the log-in link. See [log-in link](#get-userslog-intoken).

Additionally, if a user password is set they can log in directly using correct email and password combination.

```bash
curl -X POST http://hivex.revolko.com/api/v1/users/log-in \
--header "Content-Type: application/x-www-form-urlencoded" \
--data "user[email]=test@example.com&user[password]=MyNewPassw0rd"
```

## /containers
Loged-in users can see containers, create a container and delete their containers.

### GET /containers
List all containers.

```bash
curl http://hivex.revolko.com/api/v1/containers \
--header "Accept: application/json" \
--header "Authorization: Bearer <JWT token>"
```

### GET /containers/:id
Get detailed information about a container. Only user owning the contianer can see its details.

```bash
curl http://hivex.revolko.com/api/v1/containers/<id> \
--header "Accept: application/json" \
--header "Authorization: Bearer <JWT token>"
```

### POST /contianers
Create a new container. Create and start a docker container, register the new container to reverse proxy (nginx).

```bash
curl -X POST http://hivex.revolko.com/api/v1/containers \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT token>" \
--data "{\"container\": { \
    \"name\": \"test-container\", \
    \"image_name\": \"recipes-rs\", \
    \"host_port\": \"8080\", \
    \"container_port\": \"8080/tcp\", \
    \"proxy_port\": \"7080\", \
    \"env\": [\"DATABASE_URL=postgres://postgres:postgres@hivex-postgres-1/postgres\"] \
}}"
```

A `container` object defines:
 * **name** -- name of the container
 * **image_name** -- name of the image; must be downloaded on the machine
 * **host_port** -- machine port to which the container is mapped to
 * **container_port** -- combination of port/protocol that is exposed by the container (defined by image)
 * **proxy_port** -- port that is exposed on the reverse proxy and mapped to the `host_port` of the machine
 * **env** -- list of environment variables passed to the container (e.g. for passing in `DATABASE_URL`)

### DELETE /containers/:id
Delete a container. Note, the request must set the query parameter `force=true` if the Docker container is in running state.

```bash
curl -X DELETE http://hivex.revolko.com/api/v1/containers/<id>?force=true \
--header "Authorization: Bearer <JWT token>"
```

## /images
Loged-in users can create list available Docker images on the machine and create new images.

### GET /images
List all images.

```bash
curl http://hivex.revolko.com/api/v1/images \
--header "Accept: application/json" \
--header "Authorization: Bearer <JWT token>"

### POST /images/pull
Images can be pulled from the docker.hub (just like using docker pull on the machine). Note, only public images can be pulled.

```bash
curl -X POST http://hivex.revolko.com/api/v1/images/pull \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT token>" \
--data "{ \
    \"from_image\": \"fedora\", \
    \"tag\": \"41\" \
}"
```

`tag` is optional, by default is set to `latest`.

### POST /images/build
Besides pulling, images can be built from any **public** git repositories.

```bash
curl -X POST http://hivex.revolko.com/api/v1/images/build \
--header "Content-Type: application/json" \
--header "Authorization: Bearer <JWT token>" \
--data "{ \
    \"remote_url\": \"https://github.com/revolko/vegetation.git\", \
    \"name\": \"vegetation-image\", \
    \"tag\": \"my-tag\" \
}"
```

`tag` is optional, by default is set to `latest`. Note, `Dockerfile` must be in the root of the repository.