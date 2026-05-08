FROM node:26.1-bullseye-slim@sha256:8c48a1e93b03454a16c9a1819f3fffd6ec5c571a5a068f5fc1a0ade6a2431253 as node-base


FROM node-base as node-http-auth
ARG NODE_APP=.
ARG NODE_APP_NAME=http-service/server
# Add an env to save ARG
ENV NODE_APP_PATH "/app/${NODE_APP_NAME}"
COPY "$NODE_APP" /app
# Dont use exec form to interpolate correctly
CMD node $NODE_APP_PATH
