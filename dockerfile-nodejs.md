FROM node:6.14.1-alpine

RUN apk add --update --no-cache zip curl

COPY font/ /usr/share/fonts/

RUN mkdir -p /usr/app/

WORKDIR /usr/app/

COPY package-nodejs.json ./package.json
RUN npm install --production

COPY config/ ./config/
COPY server/ ./server/
COPY server-nodejs.js ./server.js

ENTRYPOINT node server.js