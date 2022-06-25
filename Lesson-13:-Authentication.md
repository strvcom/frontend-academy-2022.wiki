> Speaker: [Aron Berezkin](https://www.aronberezkin.com)

## Resources

* [Pull Request](https://github.com/strvcom/frontend-academy-2022/pull/18)
  * [Pull Request Draft](https://github.com/strvcom/frontend-academy-2022/pull/19) - Advanced: Authentication step 2 – API Routes (Won't be merged to the main branch)
  * [Pull Request Draft](https://github.com/strvcom/frontend-academy-2022/pull/20) - Advanced: Authentication step 3 – Middleware route protection (Won't be merged to the main branch)
* [Recording](https://drive.google.com/file/d/1ghrnwalQYxYLmW0zBLW0zl0pWUnOXxve/view?usp=sharing) (Google Drive)
* [Slides](https://docs.google.com/presentation/d/1WPl0U2wnF1FRc6wGO7KuZUzyo2cVa3IWU31wQUjmPeo/edit?usp=sharing) (Google Slides)
* [Slides](https://drive.google.com/file/d/1r2FbPHPUvU1azPm9aRvtR1Lx8tyAsBXv/view?usp=sharing) (PDF)

## Lesson notes

# Authentication Overview
Knowing good authentication patterns is a super important part of Frontend development, because we will face authentication implementation almost in every app. While it feels scary, mostly due to its security connection, when we outline and follow a reasonable implementation framework, the complex connected map of interactions becomes just series of steps to fulfil.  

Commonly we use authentication to **identify the user** and based on that **show them, or prevent** them from seeing, particular content in the application. This can be extended to **actions they are (or not) allowed to take**. Good authentication options **improve UX** by making the user **feel safe** and allowing them to **smoothly use the website** without unnecessary interruptions, such as inputting credentials on every reload unless they specifically choose to do so. A good example is a `remember me` option when user gives explicitly permission to persist their details in the browser, or restoring browsing website history after being signed out in the middle of a particular flow and consequently logged in back.

**Common Authentication Methods:**
- credentials
- social login
- magic link
- one time password (otp)
- biometrics
- authenticator apps
- 2FA combination of above

For a Frontend Engineer all these methods usually yield authentication tokens that we use when communicating with the backend API to authorize responses. Commonly we use [JWT tokens](https://jwt.io/) which are issued, signed, and/or verified by the backend.

## JWT Tokens
**Access Token** - is issued after successful authentication and used by Frontend until it expires. In case of expiry, a request to backend should fail with a predictable status **403** (401 is received when access token is not provided at all). How long is the expiration date depends on the security profile of the app - for financial application you should expect length in minutes or hours, while for non-security heavy apps it can be even a month or longer. Every token should have expiration date though. We usually append access token to request's **Authorization** header.

**Refresh Token** - is also issued after successful authentication and used until its expiry, which is usually significantly longer than for the access token. It has a single purpose to be sent to the API endpoint which will issue a new access token upon refresh token verification, allowing the users to continue their session without interruption. 

## Storing JWT Tokens
**LocalStorage** - is accessed on the global `window` object and basically reflects synchronous browser storage which allows retrieving items upon page reload, for example to retrieve the access token and provide it to our API client. It is susceptible to **Cross-Site Scripting(XSS)** vulnerability when malicious javascript in our app/website can retrieve the tokens from localstorage and send them to an external endpoint/database. Losing refresh token this way would be very troublesome. Server cannot interact with localstorage, therefore it allows client authentication flows only.

**Cookies** - can be accessed by javascript from the client but usually they are used in **server side environment** only, when backend sets a particular cookie on the API response and this cookie is then automatically **attached to every API request** between Frontend and Backend without us Frontend engineers doing anything. This is quite handy place for refresh token and not that much for access token because cookies are susceptible to **Cross-Site Request Forgery (CSRF)** vulnerability when a hacked makes the user initiate requests they don't want to. With cookies we can implement both client and server authentication flows.

**App Memory** - and by that I mean just pure `const` or `useState`, which is probably the safest way how to don't allow anyone to hijack our access and refresh token, but obviously this way the tokens cannot be persisted. Therefore it is a good fit only for access token.

## The Best ~~PRACTICE~~ Effort
Every approach will have some security risks and therefore we always can only make the best effort to mitigate certain vulnerabilities. One of the good approaches to tokens storage is to keep **refresh token in httpOnly, secure, sameSite cookie** and **access token in app memory only**. This way on every page reload we would lose the access token but thanks to having access to the cookies on the server side, we could generate a new one and provide it back to our client application - this flow fits Next.js SSR capabilities very well. A very good overview of such approach can be found in [this hasura article](https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/).

_Checklist and approach to come bit later_