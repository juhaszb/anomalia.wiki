The frontend of the project is implemented using Angular. This wiki page documents the structure and testing results of the frontend.

To run the frontend, follow the instructions in the frontend's [README](https://github.com/juhaszb/anomalia/blob/master/frontend/README.md).

# Structure of the application

The frontend uses the [Angular framework](https://angular.io/), which provides numerous useful features for implementing web applications. It lets us create fast and scalable applications. 

The project contains two submodul: the `public` application and `auth` module.

## The `public` module

The `public` module provides the application part, which not requiring authentication, the user can access it's functions without signing in.
It contains two page, with the corresponding components

### Login page
* Provides interface for user login.

### Registration page
* Provides interface for user registration.
