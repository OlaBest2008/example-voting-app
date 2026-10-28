FROM node:18-alpine AS base
RUN apk add --no-cache curl tini
WORKDIR /usr/local/app
RUN npm install -g nodemon
COPY package*.json ./
RUN npm ci && npm cache clean --force

FROM base AS dev
ENV NODE_ENV=development
CMD ["nodemon", "server.js"]

FROM base AS final
COPY . .
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
EXPOSE 80
CMD ["node", "server.js"]