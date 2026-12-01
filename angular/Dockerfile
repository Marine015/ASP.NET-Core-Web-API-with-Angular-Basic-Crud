FROM node:16 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build && mkdir /out && (cp -r dist/*/browser/. /out 2>/dev/null || cp -r dist/*/. /out)
FROM nginx:alpine
COPY --from=build /out /usr/share/nginx/html
EXPOSE 80
