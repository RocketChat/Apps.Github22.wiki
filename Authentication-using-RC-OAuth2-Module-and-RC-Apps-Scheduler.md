# Authentication in GitHub RC App

* Most of the essential features of GitHub can only only be accessed by an authenticated user and hence we need a mechanism to authenticate the Rocket.Chat users to GitHub.  
* We used [OAth2](https://auth0.com/intro-to-iam/what-is-oauth-2/) mechanism with [Rocket.Chat Apps Engine OAuth2](https://github.com/RocketChat/Rocket.Chat.Apps-engine/blob/alpha/src/server/oauth2/OAuth2Client.ts) module and [GitHub OAuth App](https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app).
* [Rocket.Chat Apps Scheduler API](https://developer.rocket.chat/apps-engine/fundamentals-of-apps/scheduler-api) is used to logout the user after a week.

## Authentication User Flow

![Authentication User Flow](https://user-images.githubusercontent.com/70485812/177564645-15f6a342-2b43-4933-8073-cc8e339dc889.png)


## Adding OAuth2 to Rocket.Chat App

* The First Step is to setup the OAuth2 client in the Rocket.Chat App - [Example](https://developer.rocket.chat/apps-engine/fundamentals-of-apps/oauth2-client). 
* Create a GitHub OAuth App as shown over [here](https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app) and note down the Client ID and Client Secret of the OAuth2 app.  
* The OAuthClient Setup will enable 2 setting which are needed by our Rocket.Chat App to login to GitHub using GitHub OAuth App. Enter the OAuth Apps Client ID and Client Secret of the GitHub App.

![image](https://user-images.githubusercontent.com/70485812/177425963-bc778d25-026d-4197-89d5-2bd9466a441a.png)

* We need to make a get request to the [Github Api](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps#1-request-a-users-github-identity) using client id and client secret to login using the GitHub OAuth.
* A Slash Command like [/github login](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/commands/GithubCommand.ts#L67-L71) can be used to send a message to the user which contains the login url. This Url can be seen created by using `getUserAuthorizationUrl(user:IUser)` provided by the OAuthClientInstance of the app as seen in the [authorize](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/oath2/authentication.ts#L11-L29) method of the GitHub App.
* As soon as the Url is clicked, the user is logged in to GitHub and the internal call-back function of the [OAuth Client Module](https://github.com/RocketChat/Rocket.Chat.Apps-engine/blob/alpha/src/server/oauth2/OAuth2Client.ts) is called and the users  token is saved in the apps persistent storage. 
* We can introduce our own call-back function which is called after the user had been logged in and after the OAuth client's call-back.

## Logout User using [Scheduler Api](https://developer.rocket.chat/apps-engine/fundamentals-of-apps/scheduler-api)

* Storing users token forever in Rocket.Chat Apps persistent storage can be a challenge while scaling server to millions of users.
* As soon as the user is authenticated we need to schedule a process which will delete the stored token from the server and logout the user.
* We [register a processor](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/GithubApp.ts#L152-L178) in the apps configuration using a unique ID. This processer will run [deleteOAuthToken](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/processors/deleteOAthToken.ts#L18-L49) method to delete the token.
* We use `modify.getScheduler().scheduleOnce(deleteTokenTask)` inside our custom [authorizationCallback()](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/GithubApp.ts#L47-L72) method to schedule the processer to logout the user and delete the token exactly 7 days after login.
* Some method required to get the access token or delete the access token need to be declared separately in `auth.js` as we cannot access the `OAthClientInstance` inside processers and other method. The Implementation for these can be seen over [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/auth.ts#L63-#L128)

 




