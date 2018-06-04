In this page we will introduce an advanced version of Simple project showed [here](https://github.com/selabhvl/dat250public/wiki/Running-a-simple-Java-EE-application) using the Eclipse IDE.

In our Eclipse we need to import the project. File / import / Existing project into Workspace and we launch our project.
We do not need to configure GlassFish again since we already did it for the sample case.

This advanced example contains new features, and some need to be previously configured:

* The Database will store now the content (message), the topic and the author of a Tweet.

* It has been created a "Tweets" class that will manage a List of Tweets.

* It has been implemented a login page. This one is not real in the sense that there is not user credentials checking. The password field has not any format checking neither. The login has been implemented just to simulate a session. When the user "log in" the session will keep the username and password until the "logout" button is pressed. The username is used to identify the sender of the Tweet.

* We have introduced two REST (get) operations to show how it works. One for retrieve all tweets and the other to get one tweet (asked by id).

* There has been implemented a Java Message Service based on Topic. Apart from adding the tweets to the database, if the tweet is published in a topic called "dweet", it will be processed and sent to the [Dweet platform](http://dweet.io/). We will see further how to use it and check our tweets.

## Configuring the JMS resources

To be able to use JMS, we need first to create two resources in our GlassFish control panel:

1. Connection Factory: Clients use connection factories to create the connections to the JMS provider.

2. Destination Resource: Object (tipically a Queue or a Topic) objeto (cola/tópico) to which the messages are addressed and sent, and from where the messages are received.

In our browser navigate to http://localhost:4848/common/index.jsf to open it.

First, go to "Resources" > "JMS Resources" > "Connection Factories" and press "New...". Picture below shows the configuration properties to be set. Click OK after it.

![There was an error with the image](https://i.imgur.com/cM6WS0N.png "Connection Factory") 

Second, in "Resources" > "JMS Resources" > "Destination Resources" press "New...". Configure it with the configuration provided in Picture below.

![There was an error with the image](https://i.imgur.com/pisS3Bs.png "Destination Resource") 







