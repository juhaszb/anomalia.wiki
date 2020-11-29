The frontend of the project is implemented using Angular. This wiki page documents the structure and testing results of the frontend.

To run the frontend, follow the instructions in the frontend's [README](https://github.com/juhaszb/anomalia/blob/master/frontend/README.md).

# Structure of the application

The frontend uses the [Angular framework](https://angular.io/), which provides numerous useful features for implementing web applications. It lets us create fast and scalable applications. 

The project contains two submodul: the `public` application and `auth` module.

## The `public` module

The `public` module provides the application part, which is not requiring authentication, the user can access it's functions without signing in.
It contains two page, with the corresponding components

### Login page
* Provides interface for user login.
![kép](https://user-images.githubusercontent.com/43032990/100524586-a6ad0600-31b9-11eb-9871-6b6d396ab871.png)

### Registration page
* Provides interface for user registration.
* The frontend will also validate user credentials before sending, like backend

![kép](https://user-images.githubusercontent.com/43032990/100524545-5766d580-31b9-11eb-8080-9b60bf01c539.png)


## The `auth` module

The `auth` module provides the application part, where the user must be autheneticated to use it. After signing in, the user gets JWT token from the backend, end frontend decodes it. This token provides for the frontend different roles based on the authenticated user, and the application will show the corresponding components of the role.

This module contains two page, with the corresponding components:

### Animation list page
* Users can access different part of this module based on their role.
* All user type can view, upload, buy, download or comment animation.
* Only ADMIN roled user will get animation delete function
![kép](https://user-images.githubusercontent.com/43032990/100524603-c3e1d480-31b9-11eb-8d23-32a3e9eff485.png)

### User list page
* Provides interface for user management.
* Only available for ADMIN user
* The main functionality is to list users, and delete them
![kép](https://user-images.githubusercontent.com/43032990/100524653-45d1fd80-31ba-11eb-92b1-6b21332bfe04.png)

# Components logic
In most cases of frontend development, the application doesn't have exact planned schema, and the page component operates as local god-class. We tried to outsource different part business logic, so we added [Ngrx](https://ngrx.io/) to the application. This is a redux based Angular library for persistent and independent data storage.
![kép](https://ngrx.io/generated/images/guide/store/state-management-lifecycle.png)

## A regular page component structure:
### HTML
Provides the view structure for the component
### Component
Provides a connection layer between business logic and view
### Store
Provides business logic and data to the corresponding component, but not limited to it.
### Effects
This part is managing the side effects between Component and Store communication


# Testing the frontend
## Static analysis
### Tslint
[Tslint](https://palantir.github.io/tslint/) is a linter for Typescript. It can be used to detect problems in Typescript code, categorized into severity levels like errors, warnings. We can set a common setting in `tslint.json`, which in return will provide for the frontend developers the same coding conventions. Usually the development tools warn the developers for the errors, but Tslint provide a script for us to check the whole application to have the same style, structure.
## End-to-end testing
For frontend testing we have chosen [Cypress](https://www.cypress.io/). It is a powerful tool, which not only provides end-to-end testing, but it is a complete testing framework.
### Cypress
End-to-End testing is useful to control the whole application testing (backend-frontend). All in all it provides an interface where the chosen library (here is the cypress) creates scenario which behaves like a user controlling the application, and based on the expected behaviour it shows the correct operation of the application. We created multiple test scenarios to check the expected behaviour.

![kép](https://user-images.githubusercontent.com/43032990/100524806-8120fc00-31bb-11eb-902a-69f11e68a648.png)
