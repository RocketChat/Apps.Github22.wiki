# GitHub WebHooks / Event Subscriptions

* Rocket.Chat Apps enable us to add an API End Point to our application using [ApiEndPoint Abstract Class](https://github.com/RocketChat/Rocket.Chat.Apps-engine/blob/alpha/src/definition/api/ApiEndpoint.ts) which can be used to receive HTTP requests.
* In the GitHub App we have used this `ApiEndPoint` abstract class to enable an API end point which can be used to receive a `POST(HTTP)` request.
* We allow users to subscribe to different [repository events](https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads) using the [GitHub WebHooks](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks) and the payload is received on the above mentioned API end point using a POST(HTTP) request.
* As soon as a payload is received, we will match the payload's repository event to the subscribed rooms using the persisted data and send a repository event notification in the respected rooms.

## User Flow

### Subscribing events using Slash Command 

The user can subscribe to all repository events by typing the command : `/github Owner/Repository subscribe`. If a hook already exists, then we add additional events to hook if needed and subscribe to the events.

  
![lol`](https://user-images.githubusercontent.com/70485812/177579114-8b98137e-aa53-4b77-be37-05d4e0398970.png)


### Unsubscribe to all Repository Events using slash command

The user can unsubscribe to all repository events by typing the command : `/github Owner/Repository unsubscribe`. The room will unsubscribe to the events and those events which are not required by any room will be deleted from the hook and the hook is updated. 
In below example, non of the events are required by any other room , hence whole hook is deleted.

![Untitled-2022-07-06-1957](https://user-images.githubusercontent.com/70485812/177580163-86a9af8b-4bf1-4ac7-b4b9-d3a3236c0e88.png)

### Subscribing and Unsubscribing using modal

The user can use the slash command `/github subscribe` to see a list of subscribed repository events and see options to add or delete subscriptions.

To subscribe to events of a repository, we click on the `Add Subscription` button and enter details on the next modal and click subscribe.

![Untitled-2022-07-06-2031](https://user-images.githubusercontent.com/70485812/177582892-f0100d1b-23cc-45d2-adf0-2e5d1bc3c373.png)

The user can similarly unsubscribe from events in the following fashion, by clicking on the `Delete Subscriptions` Button.

![Untitled-2022-07-06-2031](https://user-images.githubusercontent.com/70485812/177584611-16495e53-6e7b-437b-8a80-cce160ea3f88.png)
 
## Registering an API End Point 

* We make a new class which extends `ApiEndPoint` class and register this endpoint in the Rocket.Chat Applications Extended Configuration.
* As soon as we received a payload, the [post](https://github.com/RocketChat/Rocket.Chat.Apps-engine/blob/alpha/src/definition/api/IApiEndpoint.ts#L33) method will be called, so it should contain all the logic which decides what happens with a received payload.
* GitHub app uses a [`githubWebHooks`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/endpoints/githubEndpoints.ts#L17-#L91) class to add the API end point.
* Code Snippet registering this API Endpoint in the `extendConfiguration` can be seen over [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/GithubApp.ts#L179-#L183).

## Event Subscription and Persistence

* We can subscribe to GitHub WebHook Events by using the [GitHub WebHooks REST APIs](https://docs.github.com/en/rest/webhooks/repos).
* All the functions which are needed to create, update or delete a WebHook can be found in the [`githubSDK`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/helpers/githubSDK.ts).   
* Whenever we create a subscription using the [createSubscription](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/helpers/githubSDK.ts#L73-#L88) method provided by the SDK, we must persist the data which can link the hook to the room in the Rocket.Chat apps persistent storage.
* Hence, whenever a hook is created, we create a [`Subscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts) object and use the [`createSubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts#L19-#L66) method to save the WebHooks data inside the Applications persistent storage in the form of objects which extend [`ISubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/definitions/subscription.ts) interface. This is internally done by the `Subscription` class by making use of  using the `RocketChatAssociationRecords`.

## Edge Cases with WebHook

* A user can only create a unique WebHook for a specific callback URI. Hence, if we want to subscribe to the same repository events in multiple channels, we cannot just create another hook with the exact events and the exact Endpoint URI. This will lead to an error.
* Similarly if `channel1` wants to subscribe to events A,B,C of a repository and `channel2` wants to subscribe to events B,C,D , there will be an overlap of events due to the same call back URI, leading to a server error.
* Solution :
  * We make a single WebHook and Persist the data in the applications storage.
  * Whenever we want to subscribe to an event, we will first check all the current repository subscriptions of the server using [`getSubscriptionsByRepo`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts#L208-#L237).
  * If a no subscriptions exits, we will just create a new subscription using  [`createSubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/helpers/githubSDK.ts#L73-#L88).
  * If a subscription exists, we will store the `webHookId` and store all the unique subscriptions made to the repository by different rooms.
  * If our events already exists in the previously subscribed events, we will just store Subscriptions in the Persistent Storage using [`createSubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts#L19-#L66) method and use the webHookId of the existing hook. This will map the already repository subscription event to our room and when a payload is received, our room will also be in the list of subscribed room and receive notifications. This enables us to use the same WebHook to send notifications to multiple rooms instead of creating a new hook each time.
  * The code for the above mentioned solution can be found [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/handlers/ExecuteViewSubmitHandler.ts#L51-#L90).
  * Similar Logic can be used for deleting subscriptions as well. The code for unsubscribing can be found over [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/handlers/ExecuteBlockActionHandler.ts#L143-#L169).

### [Subscribing to different events from a single hook in different rooms and updating hook (EDGE CASE DEMO)](https://user-images.githubusercontent.com/70485812/177528143-cdf5f667-c2fd-4a15-ada7-7776909cd411.mp4)



### [Unsubscribing from events in a rooms and deleting non required hook events (EDGE CASE DEMO)](https://user-images.githubusercontent.com/70485812/177529002-4e0de75c-95cc-4709-80f2-b0e2ecdd3273.mp4)





   
