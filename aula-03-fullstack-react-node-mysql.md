# AULA 03 - GERAÇÃO BEZERRA - 3 CONTEINERS: CONEXÃO FULLSTACK (REACT + NODE + MYSQL IN DOCKER)

## Instalações e Comandos

* **Back**
  * `npm init -y`
  * `npm install express mysql2 cors`
* **Front**
  * `npm create vite@latest`
  * `npm install axios`
* **Docker**
  * `docker compose up --build`
  * `docker compose down -v`

## aula.sql

```sql
CREATE TABLE alunos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(60) NOT NULL,
    cpf CHAR(11) NOT NULL UNIQUE,
    telefone VARCHAR(25) UNIQUE
);

INSERT INTO 
    alunos 
        (nome, cpf, telefone) 
            VALUES
                ("João da Silva", "12345678900", "859853025326" ),
                ("Maria de Souza", "12345678901", "859853025322" ),
                ("Ana Costa", "12345678902", "859853025323");

SELECT * FROM alunos
```

## docker-compose.yml

```yaml
services:
  aula03-db:
    image: mysql:8.4
    container_name: aula03-banco
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_USER: Abel
      MYSQL_PASSWORD: 10081995
      MYSQL_DATABASE: aula03
    ports:
      - "3306:3306"
    volumes:
      - meus_dados:/var/lib/mysql
      - ./database/aula03.sql:/docker-entrypoint-initdb.d/aula03.sql:ro
  aula03-api: 
    build: ./backend
    image: aula03-api-imagem
    container_name: aula03-api-container
    ports:
      - "3000:3000"
    depends_on:
      - aula03-db
  aula03-telinha:
    build: ./frontend    
    image: aula03-telinha-imagem
    container_name: aula03-telinha-container
    ports:
      - "5173:5173"
    depends_on:
      - aula03-api

volumes:
  meus_dados:
```

## Front

### Dockerfile do front

```dockerfile
FROM node:20-alpine

WORKDIR /app 

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]    
```

### Código do front (App.jsx)

```jsx
import { useState } from 'react'
import './App.css'
import axios from 'axios'
import { useEffect } from 'react'

function App() {
  const [alunos, setAlunos] = useState()
  async function buscarAlunos(){
    const {data} = await axios.get("http://localhost:3000/alunos")
    setAlunos(data)
  }

  useEffect(()=>{
    buscarAlunos()
  }, [])

  return (
    <>
      <h1>Lista de Alunos</h1>
      <ul>
        {alunos && alunos.map((element)=>{
          return(
            <li>{element.nome} - {element.cpf}</li>
          )
        })}
      </ul>
    </>
  )
}

export default App
```

## Back

### Dockerfile do back

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["node", "index.js"]
```

### Código do back

```javascript
import express from 'express'
import mysql from 'mysql2/promise'
import cors from 'cors'

const PORT = 3000

const app = express()
app.use(express.json())
app.use(cors())

const conexao = mysql.createPool({
    host: "aula03-db",
    user: "Abel",
    password: "10081995",
    database: "aula03"
})

app.get("/", (req, res) =>{
    res.send("Minha API está Funcionando.")
})

app.get("/alunos", async (req,res)=>{
    const [alunos] = await conexao.query("SELECT * FROM alunos")
    res.json(alunos)
})


app.listen(PORT, ()=>{
    console.log(`Servidor rodando em http://localhost:${PORT}`)
})
```
