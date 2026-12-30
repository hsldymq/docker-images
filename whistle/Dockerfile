FROM node:26.15-trixie

RUN apt update && apt upgrade -y && apt install -y curl && apt clean

RUN npm install -g whistle@2.10.16

ENTRYPOINT ["w2", "run"]

EXPOSE 8899