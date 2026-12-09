FROM node:20.18.1-alpine3.20

WORKDIR /usr/local/app

ENV NODE_ENV=production
ENV PORT=8080

COPY --chown=node:node package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY --chown=node:node . .

USER node

EXPOSE 8080

CMD ["node", "server.js"]
