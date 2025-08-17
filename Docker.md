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
- Sig
<img width="706" height="389" alt="Docker" src="https://github.com/user-attachments/assets/ebcc5261-4256-4de7-b1fd-7606d04198f5" />
n in met je account of maak een account aan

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

---

### Wat is een container?

Een container draait je applicatie consistent in elke omgeving (lokaal, test, productie).

> Nu wordt er in het huis geleefd: het is actief.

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
