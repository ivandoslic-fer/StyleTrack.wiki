## Tehnologije korištene u razvoju sustava digitalnih ormara

### Backend
- **Java Spring Boot**: Koristimo Spring Boot kao osnovu za backend aplikaciju zbog njegove podrške za izgradnju kompleksnih aplikacija na jednostavan način.
- **Spring Data JPA**: Spring Data JPA olakšava rad s bazom podataka te omogućava pristup SQL podacima na deklarativan način, a koristi se za upravljanje modelima unutar PostgreSQL baze podataka.
- **PostgreSQL Driver**: PostgreSQL baza podataka koristi se kao pouzdano skladište podataka, a Spring Boot aplikacija koristi PostgreSQL web driver za povezivanje i rad s bazom.
- **Spring Security i OAuth2**: Za autentifikaciju i autorizaciju koristimo Spring Security s podrškom za OAuth2, omogućavajući prijavu putem vanjskih providera kao što su Google, Facebook i GitHub.
- **JWT**: JSON Web Token (JWT) koristi se za autentifikaciju korisnika i dodjeljivanje korisničkih uloga (role) unutar sustava. JWT omogućava siguran i pouzdan prijenos identiteta korisnika između frontenda i backenda.

### Frontend
- **React**: Frontend aplikacija razvijena je u Reactu kako bismo omogućili modernu, responzivnu i brzu korisničku interakciju.
- **Tailwind CSS i Material UI**: Kombinacija Tailwind CSS-a i Material UI-a koristi se za stilizaciju korisničkog sučelja. Tailwind CSS omogućava fleksibilnost i prilagodljivost dizajna, dok Material UI doprinosi elementima dizajna koji se lako integriraju i prilagođavaju korisničkom iskustvu.
- **Axios**: Axios se koristi za slanje HTTP zahtjeva s frontenda prema backendu, omogućujući komunikaciju i pristup podacima putem REST API-ja.

### Verzioniranje i Deployment
- **Git i GitHub**: Git omogućava verzioniranje koda, dok se GitHub koristi za timsku suradnju i verzioniranje cjelokupnog razvojnog procesa.
- **Render**: Render platforma koristi se za deployment aplikacije. Na Renderu su hostani baza podataka, backend i frontend, omogućavajući stabilan i skalabilan pristup sustavu za sve korisnike.

### Ostale komponente i alati
- **JWT i Cookie-based autentifikacija**: Korisnička autentifikacija održava se putem JWT-a, pohranjenog u kolačićima na frontend strani, kako bi se postigao siguran prijenos tokena između korisnika i servera.
- **Leaflet i OpenStreetMap**: Prikazivanje mape unutar aplikacije ostvaruje se koristeći Leaflet library za React, a mapa i podaci o mapi se dohvaćaju preko otvorenog OpenStreetMap servera.

Ova struktura omogućava nam stabilan razvoj, sigurnu autentifikaciju i jednostavno održavanje aplikacije, pružajući korisnicima optimalno iskustvo unutar digitalnog ormara.