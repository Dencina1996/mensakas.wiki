### API Customers
| Endpoint | IN (GET o POST+JSON) | OUT (JSON) |
| --- | --- | --- |
| /api/users/customers/all |  | id: id de l'usuari, first_name: nom, last_name: cognom, email: mail, phone: telefon movil, customer_id: id del customer, city: ciutat, zip_code: codi postal, street: adreça postal, number: numero de carrer, house_number: numero de porta |
| /api/users/customers/id={id} | id: id del customer | id: id de l'usuari, first_name: nom, last_name: cognom, email: mail, phone: telefon movil, customer_id: id del customer, city: ciutat, zip_code: codi postal, street: adreça postal, number: numero de carrer, house_number: numero de porta |
| /api/users/customers/search={params} | params: parametres a buscar | id: id de l'usuari, first_name: nom, last_name: cognom, email: mail, phone: telefon movil, customer_id: id del customer, city: ciutat, zip_code: codi postal, street: adreça postal, number: numero de carrer, house_number: numero de porta |
| /api/users/customers/closeto={id} | id: id del customer | id: id de l'usuari, first_name: nom, last_name: cognom, email: mail, phone: telefon movil, customer_id: id del customer, city: ciutat, zip_code: codi postal, street: adreça postal, number: numero de carrer, house_number: numero de porta |

### API Riders
| Endpoint | IN (GET o POST+JSON) | OUT (JSON) |
| --- | --- | --- |
| /api/users/riders/all |  | id: id de l'usuari, first_name: nom, last_name: cognom, active: estat, username: usuari, phone: telefon movil, latitude: latitut del rider, longitude: longitud del rider, accuracy: precisió, speed: velocitat |
| /api/users/riders/id={id} | id: id del rider | id: id de l'usuari, first_name: nom, last_name: cognom, active: estat, username: usuari, phone: telefon movil, latitude: latitut del rider, longitude: longitud del rider, accuracy: precisió, speed: velocitat |
| /api/users/riders/search={params} | params: parametres a buscar | id: id de l'usuari, first_name: nom, last_name: cognom, active: estat, username: usuari, phone: telefon movil, latitude: latitut del rider, longitude: longitud del rider, accuracy: precisió, speed: velocitat |
| /api/users/riders/active | active: estat del rider es true | id: id de l'usuari, first_name: nom, last_name: cognom, active: estat actiu, username: usuari, phone: telefon movil, latitude: latitut del rider, longitude: longitud del rider, accuracy: precisió, speed: velocitat |
| /api/users/riders/deliveries/{id} | id: id del rider | id: id de l'usuari, first_name: nom, last_name: cognom, active: estat, username: usuari, phone: telefon movil, latitude: latitut del rider, longitude: longitud del rider, accuracy: precisió, speed: velocitat |