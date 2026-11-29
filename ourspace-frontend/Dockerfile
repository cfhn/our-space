FROM node:lts AS build
WORKDIR /src
COPY --from=ghcr.io/pnpm/pnpm:12 /opt/pnpm /opt/pnpm
RUN for bin in pnpm pn pnpx pnx; do ln -s "/opt/pnpm/$bin" "/usr/local/bin/$bin"; done
COPY . .
RUN pnpm build-only

FROM nginx:mainline
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --link --from=build /src/dist /usr/share/nginx/html
