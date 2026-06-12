# Nutze ein leichtgewichtiges Node-Image
FROM node:18-alpine

# Arbeitsverzeichnis im Container festlegen
WORKDIR /app

# Abhängigkeiten kopieren und installieren
COPY package*.json ./
RUN npm install

# Den Rest des Frontend-Codes kopieren
COPY . .

# Port des Frontend-Tools (z.B. Vite nutzt oft 5173, React 3000)
EXPOSE 3000

# Startbefehl für den Dev-Server
CMD ["npm", "start"]