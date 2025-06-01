**Databanken**

**MongoDB**

MongoDB is een soort database om data in op te slagen.

Maar in plaats van data op te slagen in tabellen en rijen met gebruik van sql, doet deze database het met JSON documenten.

**Voordelen**

\- Flexibele datamodellen

\- schaalbaarheid

\- Geschikt voor ongestructureerde data

\- Hoge prestaties

\- Eenvoudige integratie

**Via DockerCompose een MongoDB opzetten**

Zet de volgende code in vs code en run daarna het via de terminal door dit in te voeren: **docker compose up -d**

<https://collabnix.com/how-to-run-mongodb-with-docker-and-docker-compose-a-step-by-step-guide/>

version: '3.8'

services:

&nbsp; mongo:

&nbsp;   image: mongo:8.0

&nbsp;   container_name: mongodb

&nbsp;   restart: always

&nbsp;   ports:

&nbsp;     - "27017:27017"

&nbsp;   environment:

&nbsp;     MONGO_INITDB_ROOT_USERNAME: admin

&nbsp;     MONGO_INITDB_ROOT_PASSWORD: admin123

&nbsp;   volumes:

&nbsp;     - mongo-data:/data/db

&nbsp;     - mongo-config:/data/configdb

&nbsp; mongo-express:

&nbsp;   image: mongo-express:latest

&nbsp;   container_name: mongo-express

&nbsp;   restart: always

&nbsp;   ports:

&nbsp;     - "8081:8081"

&nbsp;   environment:

&nbsp;     ME_CONFIG_MONGODB_ADMINUSERNAME: root

&nbsp;     ME_CONFIG_MONGODB_ADMINPASSWORD: password

&nbsp;     ME_CONFIG_MONGODB_SERVER: mongo

volumes:

&nbsp; mongo-data:

&nbsp;   driver: local

&nbsp; mongo-config:

&nbsp;   driver: local

 

 

Ga dan naar http://localhost:8081/ en vul je gebruikersnaam en passwoord in
Nu ben je op de Mongo Expresss webinterface
Hier zie je een overzicht van je databases 

 

Containers oplijsten
 






Logs van MongoDB bekijken
 







Mongo shell openen
docker exec -it mongodb mongosh -u root -p password
 
test commando’s
show dbs
db.testCollection.insertOne({ naam: "Test", status: "ok" })
db.testCollection.find()

 

Back-up maken
Deze komt in de container te staan
docker exec -it mongodb mongodump -u root -p password --out /data/db/backup
 

Docker volumes tonen
docker volume ls
 
