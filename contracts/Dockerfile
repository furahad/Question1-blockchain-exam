FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Deploy to local Anvil
CMD ["sh", "-c", "npm run deploy:local && tail -f /dev/null"]
