## Docker

Docker is een open-source platform waarmee ontwikkelaars applicaties kunnen bouwen, verzenden en uitvoeren in containers.

### Waarom Docker gebruiken?

- **Consistentie**: Applicaties werken overal hetzelfde, of het nu op een lokale machine, testomgeving of in de cloud is.
- **Efficiëntie**: Containers zijn lichter en starten sneller dan traditionele virtuele machines.
- **Flexibiliteit**: Werkt met verschillende programmeertalen en frameworks.

---

### Installatie Docker

**Stap 1**: Download Docker Desktop  
- Surf naar: [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)
- Klik op download voor Windows of Mac
- Open het gedownloade `.exe`-bestand
- Klik op *Next*
- Open Docker Desktop
- Sign in met je account of maak een account aan

<img width="706" height="389" alt="Docker" src="https://github.com/user-attachments/assets/ebcc5261-4256-4de7-b1fd-7606d04198f5" />

<img width="708" height="389" alt="Docker2" src="https://github.com/user-attachments/assets/14426acc-3f47-4f3e-86d5-c5f39bfab0fc" />

---

### Wat is een Dockerfile?

Een Dockerfile is een tekstbestand waarin je instructies zet om een Docker image te maken — een soort blueprint voor je container.

> Vergelijk het met een huis: zonder bouwplan kan het fout gaan. De Dockerfile is dat plan.

---

### Wat is een image?

Een image bevat alles wat nodig is om een app te draaien:

- De app-code  
- De programmeertaal (bijv. Python, Node.js)  
- De libraries/dependencies  
- Configuratie

> Het is als een huis dat af is, maar waar nog niemand in woont.

<img width="605" height="260" alt="Docker3" src="https://github.com/user-attachments/assets/b86d5898-cf32-4d1b-af76-bdf773b87500" />

---

### Wat is een container?

Een container draait je applicatie consistent in elke omgeving (lokaal, test, productie).

> Nu wordt er in het huis geleefd: het is actief.

<img width="919" height="516" alt="Docker4" src="https://github.com/user-attachments/assets/fc75231d-d7f4-43a0-b0c8-a9a254ff91dd" />

---

### Hoe een container runnen?

1. Clone deze repo:
   ```bash
   git clone https://github.com/docker/welcome-to-docker
   ```

2. Open een terminal in de map met de `Dockerfile` en voer uit:
   ```bash
   docker build -t welcome-to-docker .
   ```

3. Ga naar Docker Desktop → *Images* → *Run* → *Optional options*

4. Typ bij ports `0`, klik op *Next*

5. Voilà, je eigen container is gemaakt en runt 🎉

<img width="293" height="288" alt="Docker5" src="https://github.com/user-attachments/assets/d1a71fbf-0d4b-44db-9cc1-f539bf7a12ab" />

<img width="1241" height="648" alt="Docker6" src="https://github.com/user-attachments/assets/54cac644-b202-471e-a8b5-e8e1401dfd55" />

---

### Wat is Docker Compose?

Docker Compose is een tool om meerdere containers tegelijk te draaien.

> Vergelijk: als één container een huis is, dan is Compose een hele straat met huizen die samen onderhouden worden.

---

### Basiscommando’s

| Commando                     | Uitleg                                     |
|-----------------------------|--------------------------------------------|
| `docker version`            | Toont de geïnstalleerde Docker-versie      |
| `docker info`               | Toont info over containers, images, etc.   |
| `docker stop mijn-container`| Stopt een container                        |
| `docker rm mijn-container`  | Verwijdert een container                   |


<img width="605" height="217" alt="Docker7" src="https://github.com/user-attachments/assets/cede262d-272d-4d4d-847d-64a14d4aabd1" />

---

### Hoe een image maken

1. Open een command prompt in een map naar keuze
2. Typ:
   ```bash
   notepad Dockerfile
   ```

3. Plak dit erin:

   ```Dockerfile
   FROM node:18-alpine
   WORKDIR /app
   COPY package*.json ./
   RUN npm install
   COPY . .
   EXPOSE 3000
   CMD ["node", "index.js"]
   ```

4. Maak `package.json`:
   ```bash
   notepad package.json
   ```

   Plak:

   ```json
   {
     "name": "docker-test",
     "version": "1.0.0",
     "main": "index.js",
     "scripts": {
       "start": "node index.js"
     },
     "dependencies": {
       "express": "^4.18.2"
     }
   }
   ```

5. Maak `index.js`:
   ```bash
   notepad index.js
   ```

   Plak:

   ```js
   const express = require('express');
   const app = express();

   app.get('/', (req, res) => {
     res.send('Hallo vanaf Docker container!');
   });

   const port = 3000;
   app.listen(port, () => {
     console.log(`Server draait op http://localhost:${port}`);
   });
   ```
