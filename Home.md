# Welcome to the Chefbot wiki!

The Chefbot project is a Slack bot that facilitates the meal selection process. It was built using a micro-services architecture that communicate via HTTP and all the services were written with JavaScript. The awesome features this project has are the following:

* Sends direct messages on Slack with the menu for the next week
* Allows meal selection with just one click
* Allows menu customization for those days the user is not able to order o wants an alternative meal
* Reminds you if you forgot to order
* Makes you feel like you are having a real conversation with fun emojis and phrases
* Notifies the chef via email how many plates of food to prepare through a summarized report
* Makes the process easier and less error prone


## `Micro-services`

![chefbot-ms-diagram](https://chefbotassets.s3-us-west-2.amazonaws.com/ChefbotMicroSerivcesDiagram.png)

### Interactive messages

This service is in charge of handling user UI interactions in Slack. When a user interacts with a button or dropdown this service provides the interactivity and changes the content dynamically returning templates that Slack is able to render.

Available endpoints:

* `POST /interactions`
* `POST /reminder`

### Events gateway

User-related events such as **direct_message**, **app_mention** or **member_joined_channel** are handled by this micro-service, it's primary goal is to act as an orchestrator delegating the event to the appropriate micro-service: Data Management or Interactive Messages.

* `POST /slack/events`

### Data management

The unique source of truth, this is the only service that knows the implementation or CRUD with the data store, in this case the CMS Contentful. It provides the read and write endpoints to the other micro-services.

* `GET /users/active-notifications`
* `GET /users/with-pending-orders`
* `GET /users/:slackId`
* `GET /users/:userId/current-order`
* `GET /menu/active`
* `GET /menu/:menuId/orders`
* `POST /menu/active/lock`
* `POST /users/create`
* `POST /users/create-from-workspace`
* `POST /user/toggle-notification`
* `POST /user/save-order`
* `DELETE /users/:userId/menu/order`


### Report Generator

It locks the current active menu, then all the order data is retrieved and this micro-service process it and generates a PDF file that is stored on AWS S3. This PDF is a summarized report that later will be sent to the chef for his/her planning.


### Email service 

After the Report Generator service put the PDF report on S3, this lambda function gets invoked in order to fetch the PDF report and send it to the chef's personal email with all the plates of food he needs to cook for the next week.


## `3rd party services`


### Reminders CRON

This is a schedule task that gets fired 1 day before the menu closes -the date when no more orders can be submitted-. The goal of this task is  to notify the users that haven't picked from the menu yet.


### Menu Locker CRON

This is a schedule task (AWS Events Bridge Event) that fires a Lambda function that locks/closes the menu to stop receiving orders (Report Generator service) that will process all the orders.



## `Storage`

### Contentful

This is the appropriate headless CMS for this use case, it provides a user-friendly UI which the chef can use to feed the meal catalog as well as drinks and dessert. This will be the daily-basis tool for the chef where he/she can create new and delicious menus and publish them. Once a menu is published a WebHook sends a notification to the Interactive Messages MS to start the process of meal selection again.
