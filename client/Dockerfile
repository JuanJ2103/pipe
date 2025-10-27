#Etapa 1: Construccion de los recursos
FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# /disc
# /build
RUN npm run build

#Etapa 2: Construccion de la imagen
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/

EXPOSE 80

# nginx -g 'daemon off;'
CMD ["nginx", "-g", "daemon off;"]

