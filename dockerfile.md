FROM node:6.14.1-alpine

RUN apk add --update --no-cache --virtual build-dependencies build-base python

RUN mkdir -p /usr/app/

WORKDIR /usr/app/

COPY package.json ./package.json
RUN npm install

COPY angular-cli.json ./
COPY package.json ./
COPY server.js ./
COPY tsconfig-aot.json ./
COPY tslint.json ./
COPY config/ ./config/
COPY server/ ./server/
COPY src/ ./src/

ARG DEPLOY_ENV
ENV DEPLOY_ENV $DEPLOY_ENV
ARG DEPLOY_TO
ENV DEPLOY_TO $DEPLOY_TO
RUN echo "DEPLOY_ENV ===> $DEPLOY_ENV" && echo "DEPLOY_TO ===> $DEPLOY_TO"

RUN npm run build -- --environment=${DEPLOY_ENV:-dev} --target=${DEPLOY_TO:-development} --progress=false && npm prune --production && apk del build-dependencies

ENTRYPOINT node server.js