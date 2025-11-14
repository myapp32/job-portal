# ========== SERVER DOCKERFILE ==========

FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# expose port
EXPOSE 8000

CMD ["npm", "start"]

