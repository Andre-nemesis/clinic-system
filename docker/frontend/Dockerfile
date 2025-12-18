FROM node:20-alpine

WORKDIR /app

COPY frontend/web-clinica/package*.json ./
RUN npm install

COPY frontend/web-clinica .

EXPOSE 3000
CMD ["npm", "run", "dev"]
