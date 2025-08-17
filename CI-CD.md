# CI/CD Documentatie

## Wat is CI/CD?
CI/CD staat voor **Continuous Integration / Continuous Deployment**. Het betekent dat het bouwen en uitrollen van software automatisch gebeurt.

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
