# System structure

The system consists of components, which are illustrated on the first diagram. The system provides the following 9 interfaces, that users can use:

* * Uregistration: Using this interface, users can register to the webshop and start using its services afterwards.

* * Signing in: This interface lets users to log in to the webshop and use its services, which are only available after signing in, such as uploading animations, buying animations, etc...

* * Deleting user: Using this interface, users with admin role, can delete registered users from the system.

* * Fetching user data: Using this interface, user data can be retrieved.

* * Uploading animation: Through this interface, users that are logged in are able to upload animations to the webshop, publishing it for selling.

* * Browsing animation: Using this interface users can inspect the animations, which have been uploaded to the Webshop, signing in is not required.

* * Creating comment: Using this interface users that are signed in, can comment on uploaded animations.

* * Purchasing animation: Users can buy animations, through this interface, signing in is needed.

* * Deleting animation: This interface lets users with admin role to delete animations from the webshop.


![component2](https://user-images.githubusercontent.com/47385483/96029663-42c5bc80-0e5b-11eb-9dea-b7aee4234e40.png)


The user data is stored in the user database. For managing data, a separate component, the user data manager is used.  Storing animations is done the same way, using an animation database, and an animation data manager. In order to track which users purchased which animations, we create user-animation associations. User-animation associations require the ids of animations and users. Therefore, we create an interface (Query id) between the two logical components. The animation data manager has functions that are only available for users with admin role, so it must know the users’ role. The animation data manager can access this information through a dedicated interface (Query role) between the two data managers. The actions of the data managers are logged and saved to the log component. The animation manager uses the system time component to log the time an animation was purchased.


![component](https://user-images.githubusercontent.com/47385483/96029639-393c5480-0e5b-11eb-8ade-7391405866a3.png)


Extending the system’s component diagram with UMLsec, we can show security requirements. The crucial resources of the system, the databases and the log are tagged with <<critical>> stereotype. The critical aspects of the databases are also shown by using tagged values. The components using database and log are dependent on those resources, this is shown through dependencies. The dependencies are also tagged with stereotypes, indicating the security requirements that are expected during the usage of those resources. Tagged values on the interfaces, that are available for users, show which aspect of the system should be protected by the components that implement the interface.
