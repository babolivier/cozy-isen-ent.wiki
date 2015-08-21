CAS, short for *Central Authentication Service*, is a Single Sign-On solution. Its goal is to provide a single authentication to a cluster of services from different providers. Here, we'll see the basics of how CAS works, and how we use it in this app. For additionnal informations, please se [the official wiki](https://wiki.jasig.org/display/CAS/).

### Authentication walkthrough

Let's start with a basic use case: An unauthenticated user want to access a protected service, and then goes to another protected service.

#### What the user sees

The user directs its browser to the first service's URL, it's redirected to a CAS authentication form, it enters its username and password, and is then redirected to the service, this time authenticated.

It'll then direct its browser to the second service's URL. This time, the second service directly authenticate him (or at least that's what seems to happen), without having to display a login form.

#### What actually happens

Once the user requests the first authenticated service, the said service will redirect him directly to the CAS login page, which will look like this: `[CAS URL]/login?service=[callback URL]`. `[CAS URL]` is the URL on which the CAS web interface is available, and `[callback URL]` is the URL to be called after a successful authentication, if the said URL is authorized in the CAS server's configuration. When the user enters its credentials (username, password), it'll be redirected to an URL which will look like this: `[callback URL]?ticket=[Service Ticket]`. `[callback URL]` is the same as the one in the CAS login URL, and `[Service Ticket]` (or ST) is a ticket passed to the service so it can authenticate the user. The service will send a request to the CAS server with this ticket, and shall receive the user's username as a response. It's then up to the service to proceed in creating a session for the user.

The CAS server has also created a cookie in the client's browser, called the `TGC` (for Ticket Granting Cookie). Its goal is to prevent the user from logging in again and again.

The user now requests the second authenticated service. Since the said service has no interaction with the previous one, it'll also redirect the user to the CAS login form, with the same kind of URL and parameters. This time, the client's browser has a TGC, which will be detected by the CAS server. The server won't show the login form and will directly redirect the user to the service to be authenticated, again with a ST.

### How we use it in the application

#### First sign-on

When the user enters its credentials in the application's login form, the server will request the CAS server's login form, with an authorized callback URL. By parsing the HTML code, he'll send a `POST` request to the right URL with the right parameters to test the validity of the credentials.

It'll then react according to the server's response: If the server sends HTTP redirection headers (with a `302` status code), it'll mean that the credentials were correct. If there's no redirection (and a `200` status code), it'll mean that the credentials were invalid.

If the credentials' validity is confirmed, the application will store them in Cozy's Data-System, along with the TGC we extracted from the headers and another cookie (`JSESSIONID`).

#### Requesting a service

When the user asks the app for a specific service, the application will directly request the CAS login page with the right callback URL and the TGC "loaded". If it receives an HTTP redirection response, with a `302` status code, it'll mean that everything went well. It'll then send the client the "authorized URL" (with the ST in it) to be displayed in an iframe in the user's browser (so the service's session is created on the user's browser).

Please note that we make a huge difference between the CAS session and the services sessions. A CAS session is managed server-side, with the TGC being stored in the data-system. A service session is managed by the user's browser, with the service-specific cookies stored in the said browser.

If the first request doesn't receive an HTTP redirection response, it means that our TGC has expired. We'll then store temporarily the user's credentials in variables, destroy the previous credentials in the data-system, then go through the authentication process (so we can have up-to-date cookies), and request the page once again.