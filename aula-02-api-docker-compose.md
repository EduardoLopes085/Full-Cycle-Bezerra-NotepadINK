# AULA 02 - GERAÇÃO BEZERRA - CRIAÇÃO DE API E DOCKER COMPOSE

## Comandos

* `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`: COMANDO PRA LIBERAR O TERMINAL.
* `npm init -y`: INICIAR O SERVIDOR NODE. (CRIAR O `package.json`)
* `npm install express`: INSTALA A LIB PRA GERAR A API EM NODE.
* `node server.js`: RODA A API.
* `docker build -t nome_da_imagem:versao`: CRIA A IMAGEM COM UMA TAG.
* `docker compose up --build`: EXECUTA O DOCKER COMPOSE.

## DOCKERFILE

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["node" , "server.js"]
```

## SERVER.JS

```javascript
import express from 'express'

const PORT = 3000

const app = express()

app.get("/", (req, res)=>{
    res.send("Minha API está funcionando")
})

app.get("/robissu", (req,res)=>{
    res.json({
        mensagem: 'O Robissu ta nazarea'
    })
})

app.listen(PORT, ()=>{
    console.log(`Servidor rodando em http://localhost:${PORT}`)
})
```

## PACKAGE.JSON

```json
{
  "name": "minha-api",
  "version": "1.0.0",
  "description": "",
  "main": "server.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node --watch server.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "module",
  "dependencies": {
    "express": "^5.2.1"
  }
}
```

## DOCKER COMPOSE

### Somente a API

```yaml
services:
  api:
    build: .
    image: robissu-node
    container_name: container_do_robisssu
    ports:
      - "3000:3000"
```

### API + banco de dados (MySQL)

```yaml
services:
  api:
    build: .
    image: barbearia
    container_name: barbearia
    ports:
      - "3000:3000"
  database:
    image: mysql:8.4
    container_name: banco_barbearia
    environment:
      MYSQL_ROOT_PASSWORD: MYSQL_ROOT_PASSWORD
      MYSQL_USER: 'application'
      MYSQL_PASSWORD: '123456'
      MYSQL_DATABASE: 'db_barbershop'
    ports: "3306:3306"
```
