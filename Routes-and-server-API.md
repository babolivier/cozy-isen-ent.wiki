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

* A `GET` request on this route will request an authorized URL to the service `pageid` (see the quick documentation about CAS in the [related wiki page](https://github.com/babolivier/cozy-isen-ent/wiki/Basic-CAS-documentation)). The response to this request will be:
    + A `200` status code, with a JSON object as content, if the request succeeded. The `url` member contains the authorized URL to the service.
    + A `400` status code, with a JSON object as content, if the requested service is unknown. The `service` member will contain the `pageid` argument, and the `error` member will contain the full error string.
    + A `401` status code, with a JSON object as content, if no user is logged in. The `service` member will contain the `pageid` argument, and the `error` member will contain the full error string.

#### email

* A `GET` request on this route will ask the server if the automatic import of the e-mail account is activated in the configuration (see the application's README.md). The response to this request will be:
    + A `200` status code, with a JSON object as content, if the feature is active. The `active` member is a boolean set to `true`.
    + A `418` status code, with a JSON object as content, if the feature is disabled. The `active` member is a boolean set to `false`.
* A `PUT` request on this route will ask the server to create an e-mail account in cozydb with the parameters set in the configuration file. The response to this request will be:
    + A `200` status code, with a JSON object as content, if the e-mail account has been created without any problem. The `created` member is a boolean set to `true`.
    + A `304` status code, with a JSON object as content, if the e-mail account already exists (see the [related documentation](https://github.com/babolivier/cozy-isen-ent/blob/development/server/models/account.coffee#L141) for more informations). The `created` member is a boolean set to `false`.

#### logout

* A `GET` request on this route will ask the server to log the user out from CAS and to erase the user's credentials from CozyDB. The response to this request will be:
    + A `200` status code, with a JSON object as content, if everything went well. The `loggedOut` member is set to `true`.

#### servicesList

* A `GET` request on this route will ask for the services set in the application's [configuration](https://github.com/babolivier/cozy-isen-ent#configuration). The response to this request will be:
    + A `200` status code, with a JSON object as content, if everything went well. The object returned will correspond to the `services` table set in the configuration file.

#### defaultService

* A `GET` request on this route will ask for the "default" service. The default service is the one displayed once the user is logged in, and at each start of the application while its credentials are still in the database. The response to this request will be:
    + A `200` status code, with a text content, if everything went well. The content will be the service's slug, which defined in the `defaultService` field.

#### isAdminContactActive

* A `GET` request on this route will ask the server if the administration contact importation feature is enabled in the [configuration file](https://github.com/babolivier/cozy-isen-ent/tree/development#contact-configuration). The response to this request will be:
    + A `200` status code, with a JSON object as content, if the feature is enabled. The `status` member will be set to `true`.
    + A `418` status code, with a JSON object as content, if the feature is disabled. The `status` member will be set to `false`

#### contactsAdmin

* A `PUT` request on this route will ask the server to retrieve administration contacts from a vCard file. The file must be downloaded from a [Horde](http://www.horde.org/) instance, as set in the [configuration file](https://github.com/babolivier/cozy-isen-ent/tree/development#contact-configuration). The response to this request will be:
    + A `202` status code, with a JSON object as content, if the server successfully retrieved the vCard file and started importing the contacts in CozyDB.
    + A `500` status code if an error occured, with a JSON object as content, describing the error.

* A `GET` request to this route will ask the server for the state of the contact import. The response to this request will be:
    + A `200` status code, with a JSON object as content, if the importation is still processing.
    + A `202` status code, with a JSON object as content, if the importation succeeded.

In both cases, the JSON object returned will contain the import's status (the nomber of contacts processed, the total number of contacts to process, the number of contacts not affected by the operation, the number of contacts which couldn't be imported, and the number of contacts which were successfully imported).

#### changePassword

* A `POST` request on this route will ask the server to change the password. The request must contain two parameters in its body: `oldpassword`, which will be the user's current password, and `newpassword` which will be its new password. The response to this request will be:
    + A `200` status code, with a JSON object as content, if password changed succesfully.
    + A `500` status code, with a JSON object describing the error.

#### trombino/status

* A `GET` request will ask the server the group currently processing (see the [related model](https://github.com/babolivier/cozy-isen-ent/blob/development/server/models/trombino.coffee) for further information). The request to this request will be:
    + A `200` status code, with a JSON object as content, if the retrieval is still processing.
    + A `201` status code, with a JSON object as content, if the retrieval succeeded. The client must then keep requesting `GET trombino/import` to get the progress status of the second part of the students importation as Cozy contacts.

#### trombino/active

* A `GET` request on this route will ask the server if the students contact importation feature is enabled in the configuration file. The response to this request will be:
    + A `200` status code, with a JSON object as content, if the feature is enabled. The `status` member will be set to `true`.
    + A `418` status code, with a JSON object as content, if the feature is disabled. The `status` member will be set to `false`

#### trombino/import

* A `PUT` request on this route will ask the server to start retrieving students contacts from ISEN's trombinoscope. The response to this request will be:
    + A `202` status code, with a JSON object as content, if the server successfully started retrieving the data.
    + A `500` status code if an error occured, with a JSON object as content, describing the error.

* A `GET` request to this route will ask the server for the state of the contact import. The response to this request will be:
    + A `200` status code, with a JSON object as content, if the importation is still processing.
    + A `201` status code, with a JSON object as content, if the importation succeeded.

**Concerning `GET /trombino/import`**: In both cases, the JSON object returned will contain the import's status (the nomber of contacts processed, the total number of contacts to process, the number of contacts not affected by the operation, the number of contacts which couldn't be imported, and the number of contacts which were successfully imported).