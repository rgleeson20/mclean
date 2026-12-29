ARG VARIANT="22-bookworm"
FROM mcr.microsoft.com/devcontainers/typescript-node:4-22-bookworm

USER node

WORKDIR /home/node/app
RUN chown -R node:node /home/node/app

RUN node -c "npm install -g @angular/cli npm"

COPY --chown=node:node . .
