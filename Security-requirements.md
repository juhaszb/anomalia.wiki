# Security requirements

## Biztonsági követelmények és célok

* Bizalmasság
* * User adatokat csak az adott user és admin tudja
* * Adminisztrátor az oldalon mindenhez hozzáférhet
* Integritás
* *  User csak saját adatait módosíthatja
* * Admin minden user adatait módosíthatja
* * Csak admin törölhet usereket
* Elérhetőség
* * Mindig legyen elérhető
* Authentikáció
* * Felhasználók csak bejelentkezés után használhatja a rendszert
* Authorizáció
* * Usert/Képet csak admin törölhet
* Auditálás
* * Logolni kell

## Asset
* fizikai asset (szerver)
* emberi asset (felhasználók)
* logikai asset (adatbázis)

## Támadó modell kidolgozása

* Megszemélyesítés (spoofing)
* * Valaki szósöl endzsiníringgel ellopja a jelszót
* Hamisítás (tampering)
* * Másik felhasználó képét megváltoztatja
* Tevékenység letagadás (repudiation)
* * Valaha belépett
* Információ szivárgás (information disclosure)
* * Bejelentkezve maradt és más látja
* Szolgáltatás-megtagadás
* * Elvágod a netet
* Jogosultsági szint emelés
* * Sima felhasználó megpróbál admin jogokat szerezni


![Házi feladat ábrák-Dataflow](https://user-images.githubusercontent.com/36887090/96032581-2b88ce00-0e5f-11eb-9209-b9464f3f3357.png)

# Security functionality requirements

First of all, in this application we need to use authentication. We will use password based authentication (we could use biometric or even hardware token based authentication, but in case of this application that wouldn't be practical). The user will log in through a browser. 

A user can be an administrator or a user. There are certain actions only administrators can do, because of this, we have to check if he is authorized to make it. (For example: only an administrator can delete a user). To achieve this, we use Role-based access control (RBAC).

Administrators can access the personal data. They can delete users, pictures, animations and of course have all the features that a normal user has.

We have to make sure nobody outside of administrators has access to the users personal data. We have to encrypt the personal data if we intend to send it through an otherwise unencrypted channel. We have to store the passwords securely. (Hash and salt them, not even with physical access to the hardware can they be converted back to the original password). To protect the accounts we should make a password policy (Password has to be n characters long, has to contain at least one special character).