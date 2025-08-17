## MongoDB
**MongoDB** is een type database om data op te slaan.  
In plaats van data in tabellen en rijen met SQL op te slaan, gebruikt MongoDB **JSON-documenten**.

### Voordelen
- Flexibele datamodellen  
- Schaalbaarheid  
- Geschikt voor ongestructureerde data  
- Hoge prestaties  
- Eenvoudige integratie  

## MongoDB opzetten met Docker Compose
Zet de volgende code in **VS Code** en run het via de terminal met:

```bash
docker compose up -d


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

 ```

<img width="605" height="299" alt="Databanken" src="https://github.com/user-attachments/assets/fce864f7-9ef3-4cc3-b5f3-6eda3f8a6b99" />

<img width="605" height="98" alt="Databanken2" src="https://github.com/user-attachments/assets/37fd2dfe-a0c6-4d9b-bd4c-23a463c043c6" />

<br><br>

---
<br><br>
Ga dan naar http://localhost:8081/ en vul je gebruikersnaam en passwoord in
Nu ben je op de Mongo Expresss webinterface
Hier zie je een overzicht van je databases 
---
<br><br>

<img width="594" height="523" alt="Databanken3" src="https://github.com/user-attachments/assets/b9052c26-ec19-49e0-962a-db5aa476a744" />

<img width="605" height="299" alt="Databanken" src="https://github.com/user-attachments/assets/3ce58320-c799-49c8-ac1a-9a6459ac5600" />

---

### Handige commando’s

| Actie                               | Commando / Instructie |
|------------------------------------|---------------------|
| Containers oplijsten                 | `docker ps` |
| Logs van MongoDB bekijken            | `docker logs mongodb` |
| Mongo shell openen                   | `docker exec -it mongodb mongosh -u root -p password` |
| Testcommando’s in Mongo shell        | `show dbs`<br>`db.testCollection.insertOne({ naam: "Test", status: "ok" })`<br>`db.testCollection.find()` |
| Back-up maken (komt in de container)| `docker exec -it mongodb mongodump -u root -p password --out /data/db/backup` |
| Docker volumes tonen                 | `docker volume ls` |
---
<br><br>
 ---
###Containers oplijsten.  

<img width="605" height="87" alt="Databanken4" src="https://github.com/user-attachments/assets/75c9cf4f-5c7b-44d3-b34b-285f01e6aa81" />
<br><br>
---
###Logs van MongoDB bekijken.

<img width="605" height="283" alt="Databanken5" src="https://github.com/user-attachments/assets/f8755ef2-ed80-4f95-9ad8-ea826a4967e8" />
<br><br>
---
###Mongo shell openen. 

<img width="605" height="348" alt="Databanken6" src="https://github.com/user-attachments/assets/a3353c7a-9d1a-4463-9269-a300ef825292" />
<br><br>
---
###Testcommando’s in Mongo shell.

<img width="605" height="245" alt="Databanken7" src="https://github.com/user-attachments/assets/48344c4a-cc90-41fc-b5d0-260b5b14d204" />
<br><br>
---
###Back-up maken (komt in de container).

<img width="605" height="148" alt="Databanken8" src="https://github.com/user-attachments/assets/8eef6702-badf-4179-bacf-f7a326112e8a" />
<br><br>
---
###Docker volumes tonen.

<img width="605" height="89" alt="Databanken9" src="https://github.com/user-attachments/assets/7548c415-972e-48a8-ac62-a03160fe65b3" />

---






