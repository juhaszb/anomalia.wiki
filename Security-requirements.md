## Security requirements and goals

Knowing the funcitional requirements we can outline the system and its environment. The system is used by the users and the admin, and it also has interactions with them. The requests received from the admin and users and their behaviour cannot be controlled, so these interactions raise trust issues. It is shown as red dashed lines on the diagrams. 
The security requirements of the webshop are in six category: CIA and AAA. Each category has its own requirements, which are the following:

* Confidentiality
    * Only administrators and the user who owns the data can access user data.
    * Administrators are able to access every data on the webpage.

* Integrity
    * Users can only edit their own data.
    * Admins can edit every users' data.
    * Only admins can delete users.

* Availability
    * Every function of the website should be always available.

* Authentication
    * Users can only use the website after signing in (Except the register and browse function)

* Authorization
    * Only administrators can delete users and animations

* Auditing
    * Every user action will be logged.

### Webshop and its environment
![Házi feladat ábrák-Enviroment](https://user-images.githubusercontent.com/47385483/96169052-dd88ce80-0f21-11eb-9d5e-54ef98492ae9.png)

## Assets
* Physical assets (server)
* Human assets (users)
* Logic assets (database)

## Attack model elaboration

* Spoofing
    * Stealing a password with social engineering

* Tampering
    * Changing other users' animations

* Repudiation
   * Denying of buying an animation

* Information disclosure
    * Staying signed in and someone else starts using the account

* Denial of service
    * Trying to block the communication between the server and the clients

*  Elevation of privilege
    * Trying to get admin privileges as a normal user

## The system's dataflow diagram
![Házi feladat ábrák-Dataflow](https://user-images.githubusercontent.com/36887090/96032581-2b88ce00-0e5f-11eb-9209-b9464f3f3357.png)

## Security functionality requirements

First of all, in this application we need to use authentication. We will use password based authentication (we could use biometric or even hardware token based authentication, but in case of this application that wouldn't be practical). The user will log in through a browser.
 
The user can also be an administrator. There are certain actions only administrators can do, because of this, we have to check if he is authorized to make it. (For example: only an administrator can delete a user). To achieve this, we use Role-based access control (RBAC).

Administrators can access the personal data. They can delete users, pictures, animations and of course have all the features that a normal user has.

We have to make sure nobody outside of administrators has access to the users personal data. We have to encrypt the personal data if we intend to send it through an otherwise unencrypted channel. We have to store the passwords securely. (Hash and salt them, not even with physical access to the hardware can they be converted back to the original password). To protect the accounts we should make a password policy (Password has to be n characters long, has to contain at least one special character).