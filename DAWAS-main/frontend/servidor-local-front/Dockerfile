# especifica versao de sistema operativo com base
FROM node:20-alpine

# Define a pasta onde o codigo vai ser executado
WORKDIR /app

# Copia os arquivos package.json e package-lock.json para a pasta /app
COPY package*.json ./

# Instala as dependencias do projeto
RUN npm install

# copia o codigo fonte para a pasta /app
COPY . .

# Informar a porta que aplicaçao vai usar
EXPOSE 3000

# comando para executar a aplicaçao em modo de desenvolvimento
CMD ["npm", "run", "dev"]

