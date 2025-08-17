## Wat is CI/CD?
Het bouwen en uitrollen van software automatisch gebeurt.

### Uitleg:
- **Continuous Integration (CI):** Elke verandering in de code wordt automatisch getest en samengevoegd.
- **Continuous Deployment (CD):** De software wordt automatisch naar de server of omgeving gestuurd zodra alles werkt.

Kortom: je hoeft het niet handmatig te doen, het gebeurt vanzelf en sneller.

---

## Voordelen van CI/CD
- **Snellere feedback:** Fouten in code worden vroeg gedetecteerd.  
- **Automatisering:** Build, test en deployment worden automatisch uitgevoerd.  
- **Consistente builds:** Elke keer hetzelfde proces, minder menselijke fouten.

---

## Docker Image bouwen via CI/CD

### Stappen:
1. Klik in je repository op **Add file → Create new file**.
2. Maak een map `ci-cd/` door een nieuwe file te maken zoals `ci-cd/Dockerfile`.
3. Voeg de volgende inhoud toe aan `Dockerfile`:

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```
<br><br>
<img width="605" height="191" alt="ci-cd" src="https://github.com/user-attachments/assets/604e0558-9d77-4a1d-ba7b-02ac5830d072" />


Maak een bestand app.js
Zet de volgende inhoud in app.js:

```javascript
const express = require('express'); 
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (_, res) => {
  res.send('Hello from Docker + GitHub Actions CI/CD!');
});

app.listen(port, () => {
  console.log(`App listening at http://localhost:${port}`);
});
```
Maak een bestand package.json
Zet de volgende inhoud in package.json:

```json
{
  "name": "docker-github-actions-example",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

## Workflow toevoegen

### Stappen:

1. Ga in je repository naar **Add file → Create new file**.

2. Vul als bestandsnaam in:  
   `.github/workflows/docker-image.yml`.

3. Zet de onderstaande workflow erin en commit:

```yaml
name: Publish Docker image

on:
  push:
    branches: ["main"]

jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Debug — list files
        run: ls -R

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build Docker image
        run: |
          IMAGE_ID=ghcr.io/${{ github.repository_owner }}/it-landscape
          IMAGE_ID=$(echo $IMAGE_ID | tr '[:upper:]' '[:lower:]')
          docker build ./ci-cd --tag $IMAGE_ID:latest
          docker build -f ./ci-cd/Dockerfile ./ci-cd --tag $IMAGE_ID:latest

      - name: Push Docker image
        run: |
          IMAGE_ID=ghcr.io/${{ github.repository_owner }}/it-landscape
          IMAGE_ID=$(echo $IMAGE_ID | tr '[:upper:]' '[:lower:]')
          docker push $IMAGE_ID:latest
```
<br><br>
<img width="524" height="269" alt="ci-cd2" src="https://github.com/user-attachments/assets/4b73f328-d1b7-4fd1-88d3-660509814b2f" />
---
<img width="605" height="385" alt="ci-cd3" src="https://github.com/user-attachments/assets/c3893f8b-0f0f-440d-ad4d-389d36678937" />
