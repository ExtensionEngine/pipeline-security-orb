FROM node:24.23.0-trixie-slim@sha256:83079001d4ca6bf276035aa1c7b819b9542fc87a858a4fdc52ccc014bbf92143 as base

RUN apt-get update && apt-get install -y --no-install-recommends dumb-init
ENTRYPOINT ["dumb-init", "--"]

###

FROM node:24.23.0-trixie@sha256:2d5b3bbabeb66d5e7085875cd770003ce5f8cb1fec00843ed6f48546a22cdc85 as install

WORKDIR /usr/src/app

ENV PNPM_HOME="/pnpm"
ENV PNPM_VERSION=12.25.1
ENV PATH="$PNPM_HOME/bin:$PATH"
RUN wget -qO- https://get.pnpm.io/install.sh | ENV="$HOME/.bashrc" SHELL="$(which bash)" bash -

COPY package.json pnpm-lock.yaml ./

###

FROM install as dependencies

ENV NODE_ENV production
RUN --mount=type=cache,id=pnpm,target=/pnpm-store pnpm install --prod --frozen-lockfile --store-dir /pnpm-store

###

FROM install as build

# Explicitly preserve src dir hierarchy to resolve TS18003 during the build phase
COPY src/ ./src/
COPY tsconfig.json tsconfig.tsbuildinfo ./
RUN --mount=type=cache,id=pnpm,target=/pnpm-store pnpm install --frozen-lockfile --store-dir /pnpm-store
RUN pnpm run build

###

FROM base AS configure

WORKDIR /usr/src/app
COPY --chown=node:node --from=dependencies /usr/src/app/node_modules ./node_modules
COPY --chown=node:node --from=build /usr/src/app/dist ./dist

###

FROM configure AS run

ENV NODE_ENV production
USER node
CMD [ "node", "dist/index.js" ]
