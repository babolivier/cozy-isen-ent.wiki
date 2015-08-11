As of now, the server provides several routes. Each route makes use of the HTTP protocol to communicate with a client in the most efficient way possible.

The routes list can be found in [routes.coffee](https://github.com/babolivier/cozy-isen-ent/blob/development/server/controllers/routes.coffee), but will be described here for simplicity's sake. Please note that we may be describing routes that are currently in the `development` branch but not yet in the master, as this documentation aims to help developpers.

Each route will be named by its URL, and will explain how the server replies to each kind of requests defined in the application router.

A server error, wether caused by an unexpected error thrown by the americano server or by another kind of error thrown via a callback function, will always result in a `500` HTTP status code. The response will be a JSON object with an `error` member containing the error. As this applies to each route, we're not mentionning it any further.

For most request, you can deduce the response's content based on the HTTP status code. However, they'll always have a content (usually a JSON object) in case you want to play around with it.

#### login

* A `GET` request on this route will check if there's already an user logged in. The response to this request will be:
    + A `200` status code, with a JSON object as content, if there's an user logged in. The `isLoggedIn` member is a boolean set to `true`.
    + A `401` status code, with a JSON object as content, if there's no user logged in. The `isLoggedIn` member is a boolean set to `false`.
* A `POST` request on this route will ask the server to try and log the user in. The request must contain two parameters in its body: `username` which will contain the CAS username, and `password` which will contain the CAS password. The respose to this request will be:
    + A `200` status code, with a JSON object as content, if the request succeeded. The `status` member is a boolean set to `true`.
    + A `401` status code, with a JSON object as content, if the server couldn't log the user in. The `status` member is a boolean set to `false`.

#### authUrl/:pageid

* A `GET` request on this route will request an authorized URL to the service `pageid` (see the quick documentation about CAS in the appropriate wiki page). The response to this request will be:
    + A `200` status code, with a JSON object as content, if the request succeeded. The `url` member contains the authorized URL to the service.
    + A `400` status code, with a JSON object as content, if the requested service is unknown. The `service` member will contain the `pageid` argument, and the `error` member will contain the full error string.
    + A `401` status code, with a JSON object as content, if no user is logged in. The `service` member will contain the `pageid` argument, and the `error` member will contain the full error string.

#### email

* A `GET` request on this route will ask the server if the automatic import of the e-mail account is activated in the configuration (see the application's README.md). The response to this request will be:
    + A `200` status code, with a JSON object as content, if the feature is active. The `active` member is a boolean set to `true`.
    + A `418` status code, with a JSON object as content, if the feature is disabled. The `active` member is a boolean set to `false`.
* A `PUT` request on this route will ask the server to create an e-mail account in cozydb with the parameters set in the configuration file. The request must contain two parameters in its body: `username` which will contain the CAS username, and `password` which will contain the CAS password. The validity of these parameters won't be tested as this request is supposed to be made after a successful `POST` on `login`. The response to this request will be:
    + A `200` status code, with a JSON object as content, if the e-mail account has been created without any problem. The `created` member is a boolean set to `true`.
    + A `304` status code, with a JSON object as content, if the e-mail account already exists (see the [related documentation](https://github.com/babolivier/cozy-isen-ent/blob/development/server/models/account.coffee#L141) for more informations). The `created` member is a boolean set to `false`.