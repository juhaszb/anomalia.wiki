The backend of the project is implemented using Python with the Django web framework. This wiki page documents the structure, security aspects and testing results of the backend.

To run the backend, follow the instructions in the backend's [README](https://github.com/juhaszb/anomalia/blob/master/backend/README.md).

# Structure of the project

The backend uses the [Django framework](https://www.djangoproject.com/), which provides numerous useful features for implementing web applications. It lets us create fast, scalable and secure applications. We also use the [Django REST Framework](https://www.django-rest-framework.org/), which extends Django to make it easier to create REST API functionality.

The project contains two Django applications: the `user` application and `animation` application.

## The `user` application

The `user` application provides the functionality related to managing users of the system, eg. registration, logging in and out, and deleting users. It provides views using Django REST Framework. In Django, URLs are mapped to views, so views have to process incoming requests and send the responses.

For managing users, these are the views in `views.py`:

- **User registration**: a POST request that contains the username and password. A new user is created with the given credentials.
- **User login**: a POST request that contains the username and password. If a user exists with the given credentials, send a JWT token pair as response (more on this in the security section).
- **User logout**: a POST request that contains a logged in user's refresh token. This token gets blacklisted.
- **List users**: an admin user can request a list of all users in the system. The list returned contains the ID and username of each user.
- **Delete user**: an admin user can delete a user given with an ID.

The application also provides serializers for the REST API in `serializers.py`. These manage how objects in the system can be represented in a JSON response: the `UserSerializer` loads the user's ID and username for the list of users, and the `UserTypeTokenObtainPairSerializer` adds the user's type (admin or normal) to the token pair returned after a successful login (this is useful for the frontend to know if the logged in user is an admin or not).

## The `animation` application

The `animation` application provides the main functionality of the system. It lets users upload, download, buy and comment animations in the CAFF format. It also makes it possible for admin users to delete animations.

For parsing and validating the files uploaded by users, it uses the C++ parser created in the second phase of this homework. The C++ code is exported as a Python module using pybind11 - for details, see the source code and documentation of the parser. For generating preview images, it loads the first CIFF image of the CAFF file, uses the parser's ability to create a [PPM image](https://en.wikipedia.org/wiki/Netpbm) from a CIFF file, then uses the [Pillow](https://pillow.readthedocs.io/en/stable/) imaging library for Python to convert the PPM image to a JPEG image, that can be sent to a browser.

The applications manages its data using Django models in `models.py`. The `Animation` model contains the data about an animation: its owner, path of the preview image on the server, the URL of the preview image that can be sent to browsers, the CAFF file itself, and the users who have bought the animation. The owner is a foreign key that references a `User` instance, and the users who have purchased are referenced with a many to many connection to `User` instances.

The `Comment` model stores the data for a comment on an animation. It references the animation with a foreign key to an `Animation` instance, and it contains the text of the comment.

The following views are defined for the application:

- **List animations**: a logged in user can request a list of animations currently in the webshop. The response contains the ID, preview image URL, and whether the user has bought the animation.
- **Upload animation**: a POST request with the uploaded animation file. The uploaded content is parsed with the parser, a preview image is generated, and the animation is saved in the database. If there are errors while parsing, the upload is discarded and it doesn't get saved in the database.
- **Buy animation**: a user can buy the chosen animation. The animation gets added to the user's set of purchased animation.
- **Download animation**: a user can download an animation they have already purchased. If they haven't purchased it, they can't download it.
- **Load animation comments**: a logged in user can view the comments for an animation.
- **Comment animation**: a logged in user can comment on an animation. The text of the comment is sent in a POST request.
- **Delete animation**: an admin user can delete animations from the system. When deleting an animation, the uploaded CAFF file and the generated preview image also gets deleted.

The `animation` application also contains serializers for the REST API responses. The `AnimationResponseSeralizer` gets the ID and preview URL of the animation, and whether the current user has purchased it. The `CommentSerializer` returns the ID and text of a comment.

## Configuration of the backend

There is actually a third Django application in the project, with the same name as the project itself: `webshop`. In Django, this application is used for generic configuration and settings of the project.

The `settings` module consists of three files. This is in contrast with the default Django way of working with `settings`, when it is a single-file Python module. This way makes it possible to create different configurations for local development and production deployment: currently in this project there are the `base.py`, `local.py` and `production.py` files under `settings`.

`base.py` contains the common settings of the project that are relevant for both local and production environments. `local.py` and `production.py` import the base settings and only add or overwrite configuration where necessary. The main differences between a local and production environment are that for local development `DEBUG` is enabled, and all origins are allowed via CORS. These are not enabled in production for security reasons.

# Security considerations of the backend

Security is a critical aspect of any web based application, especially where users can interact with and even upload content to the application. This backend has been created with security as a priority.

## User authentication

One of the most important parts of security is the authentication of users. In this application, user authentication is implemented using [JSON Web Tokens](https://jwt.io/). JWT is a simple and secure way of transmitting information between the user and the backend. This project uses the [SimpleJWT](https://github.com/SimpleJWT/django-rest-framework-simplejwt) plugin for the Django REST Framework, which is a well-maintained and frequently used library for authentication in Django and REST systems.

A user can log in with a username and a password. If the credentials match, a JWT token pair is sent as a response: an access token and a refresh token. The refresh token is used to request a new access token when the access token expires - it is only valid for a short time, while refresh token is valid for a longer period of time. When the refresh token expires, the user has to login again using their name and password.

To access protected API endpoints, the incoming request has to contain the `Authorization` header with the access token. The backend verifies if this is valid or not, and whether the user is an admin (if necessary for the current operation).

JWT also makes it possible to include extra information in the payload. We use this feature to include whether the user is an admin or a normal user in the system. This is used by the frontend of the project to decide if we have to show admin-only features to the current user. (Of course, it isn't the frontend that provides security: even if somehow a normal user sends a request to an admin-only endpoint, the backend verifies if the user has admin rights.)

## HTTPS

HTTPS encrypts the communication between the web application and its clients. The application itself works with either HTTP or HTTPS; it is the responsibility of the deployment and operation to configure a webserver that supports and uses HTTPS. It is *strongly recommended* to always use this webshop with HTTPS on production deployments, because usernames, passwords and other protected data like purchased animations are transferred between the frontend and backend. Plain unencrypted HTTP should only be used for local development. Here is an example nginx config for a deployment using nginx and uwsgi, that uses HTTPS and also redirects every HTTP request to HTTPS (the certificate and key should be placed in the appropriate directory):

```
server {
    listen       80 default_server;
    listen       [::]:80 default_server;
    server_name  _;

    return 301 https://$host$request_uri;
}

server {
    listen       443 ssl default_server;
    listen       [::]:443 ssl default_server;
    server_name  your.server.name;
    root         /var/www;

    ssl_certificate /etc/ssl/certs/cert.crt;
    ssl_certificate_key /etc/ssl/private/cert.key;

    location / {
        include uwsgi_params;
        uwsgi_pass 127.0.0.1:3031;
    }
}
```

## Validating user generated data

In this system, users can upload their own CAFF animation files to the server. This poses some security risks, because user generated data may not be in the expected format or it might be sent with malicious intent.

The application uses the CAFF parser developed in C++ to check the uploaded content. If the parser is unable to parse the data as a CAFF file, the server discards the uploaded file, and it isn't saved into the database or to the filesystem.

Other user generated data mostly include login details and other request parameters in this system. These are used in database queries, so SQL injection could be a problem - however, using Django's models for managing data takes care of this by default with parameterized queries, and these values are never used in SQL statements with simple string concatenation.

## Secure Django configuration

A Django-based backend generally does not need a lot of extra configuration for security, because Django comes with a set of sane defaults. However, there are some settings that need to be properly configured.

As mentioned in the structure section, we are able to use different settings for development and production. Production settings are supposed to provide the highest security: in this case, this means that we don't send debug information in the response when some error happens, and that CORS is set up not to allow all origins. Both of these are useful for development, but can be security issues in a real deployment, so in these cases the production settings should be used.

Django uses a secret key for some of its features. This is configured in the `settings` module in a default Django setup, but this project reads it from an environment variable instead. This makes it easier to create a new key and replace it if necessary, and it prevents a developer from accidentally committing the key to a version control system like GitHub.

To set the secret key, use the environment variable `SECRET_KEY`. To set the desired settings module, set the `DJANGO_SETTINGS_MODULE` environment variable to either `webshop.settings.local` or `webshop.settings.production`.

# Testing the backend

For testing the backend, we used a combination of static analysis and dynamic testing tools. We used Pylint and Bandit for static analysis, and Postman to test the functionality of the system.

## Static analysis

### Pylint

[Pylint](https://www.pylint.org/) is a linter and static analysis tool for Python. It can be used to detect problems in Python code, categorized into severity levels like errors, warnings, recommended refactorings and coding conventions. We also used the Pylint Django plugin, which provides additional analysis for Django projects.

For analysing the code, we ran Pylint set to notify about fatal errors and other errors. Here is the result with the final code:

```
$ pylint --load-plugins pylint_django --disable=all --enable=F,E animation user webshop

************* Module animation.models
animation/models.py:18:0: E5142: User model imported from django.contrib.auth.models (imported-auth-user)
************* Module user.views
user/views.py:18:0: E5142: User model imported from django.contrib.auth.models (imported-auth-user)
************* Module user.serializers
user/serializers.py:12:0: E5142: User model imported from django.contrib.auth.models (imported-auth-user)

------------------------------------------------------------------
Your code has been rated at 9.34/10
```

Pylint complains about importing the `User` model directly. This is from the Pylint Django plugin, but in this project, this is not a real problem, since we don't want to use a different user model than Django's default.

Running Pylint with more checks enabled results in a high number of mostly irrelevant issues. We found that during development, these settings provide a good balance and they helped discover some issues without running the code, and at the same time didn't overwhelm us with unnecessary messages.

### Bandit

[Bandit](https://github.com/PyCQA/bandit) is a security linter for Python that helps developers discover potential security issues in their code. We used Bandit with its default settings throughout development, which is to report all issues it finds. With the final code, it doesn't report any issues:

```
$ bandit -r animation user webshop

[main]  INFO    profile include tests: None
[main]  INFO    profile exclude tests: None
[main]  INFO    cli include tests: None
[main]  INFO    cli exclude tests: None
[main]  INFO    running on Python 3.8.6
Run started:2020-11-27 18:16:50.582355

Test results:
        No issues identified.

Code scanned:
        Total lines of code: 461
        Total lines skipped (#nosec): 0

Run metrics:
        Total issues (by severity):
                Undefined: 0.0
                Low: 0.0
                Medium: 0.0
                High: 0.0
        Total issues (by confidence):
                Undefined: 0.0
                Low: 0.0
                Medium: 0.0
                High: 0.0
Files skipped (0):
```

## Dynamic functional testing

For testing the functionality of the running system, we used Postman to send requests and verify the behaviour and response of the system. We also used VS Code's debugger to monitor the state of the code.

First, we checked all REST endpoints of the system with valid inputs to check if the system responds in the expected way. Then we also tried to send some invalid inputs to the system: trying to upload files that are not CAFF, trying to access endpoints with no authentication, trying to access admin-only features as a normal user etc. In this section, there are some example test cases with the expected and received results.

### Upload a correct animation with a logged in user

A user sends a POST request with the authorization headers set in the request, and sends a valid CAFF animation in the request body.

**Expected behaviour:** the system receives and processes the animation.

**Observed behaviour:** the server returned HTTP 204 No Content, which means that it has in fact processed the request, and it doesn't have to return any content.

### Download a purchased animation

A user sends a download request for an animation they have already purchased. Authorization is sent correctly in the header

**Expected behaviour:** the server sends the CAFF file in the response body.

**Observed behaviour:** the server sent the file correctly in the response body with response code HTTP 200 OK.

### Upload a file that is not CAFF

A user tries to upload something that is not a valid CAFF animation. Authorization is set correctly.

**Expected behaviour**: the server doesn't process the upload content as a CAFF animation, doesn't save it and sends an error code in the response.

**Observed behaviour**: the server responded with HTTP 400 Bad Request, which indicates that the content of the request was incorrect. Getting the list of animations afterwards also shows that the server didn't add a new animation to the system.

### Get list of animations without logging in

An unauthenticated user requests the list of animations in the system. There is no authentication in the request.

**Expected behaviour**: the server doesn't send the animation list in the response and sends an error response.

**Observed behaviour**: the server responded with HTTP 401 Unauthorized, and didn't send the list of animations.

### Delete user without being an admin

A user sends a request to delete another user. The user who sends the request is not an admin user, otherwise the authentication header is set correctly.

**Expected behaviour:** the system doesn't delete the user, and sends an error response.

**Observed behaviour:** the server sent an HTTP 403 Forbidden response, and the user didn't get deleted from the system.