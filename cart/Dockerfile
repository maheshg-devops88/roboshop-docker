FROM node:20
WORKDIR /app 
COPY *.js . 
COPY package.json .  
RUN npm install 
ENV REDIS_HOST=redis
ENV CATALOGUE_HOST=catalogue
ENV CATALOGUE_PORT=8080
CMD [ "node", "server.js" ]
