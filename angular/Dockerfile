FROM node:12-buster AS build
WORKDIR /app
COPY package*.json ./
RUN npm install --no-audit --unsafe-perm
COPY . .
RUN npm run build -- --prod

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/angular /usr/share/nginx/html
EXPOSE 80
