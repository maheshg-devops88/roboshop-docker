FROM node:20
WORKDIR /app 
COPY *.js . 
COPY package.json .  
RUN npm install 
ENV MONGO=true
ENV REDIS_URL='redis://redis:6379'
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD [ "node", "server.js" ]
