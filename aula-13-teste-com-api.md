# AULA 13 - TESTE COM API

## Instalações e comandos

```bash
npm init -y
```

```bash
npm install express mysql2
```

```bash
docker compose up -d
```

## Banco de dados

### docker-compose.yml

```yaml
services:
  banco: 
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: lojinha
      MYSQL_USER: abel
      MYSQL_PASSWORD: minhasenhadificil
    ports:
      - "3307:3306"
    volumes:
      - meus_dados:/var/lib/mysql
      - ./db.sql:/docker-entrypoint-initdb.d/db.sql:ro
volumes:
  meus_dados: 
```

### db.sql

```sql
CREATE TABLE pedidos(
  id INT PRIMARY KEY,
  status VARCHAR(10)
);

INSERT INTO pedidos 
  VALUES 
    (9, "aberto"),
    (7, "fechado"),
    (5, "cancelado");
```

### banco.js

```javascript
import mysql from "mysql2/promise";

export const conexao = mysql.createPool({
  host: "127.0.0.1",
  port: 3307,
  user: "abel",
  password: "minhasenhadificil",
  database: "lojinha",
});
```

## API

### server.js (versão inicial)

```javascript
import express from "express";
import mysql from "mysql2/promise";

const conexao = mysql.createPool({
  host: "127.0.0.1",
  port: 3307,
  user: "abel",
  password: "minhasenhadificil",
  database: "lojinha",
});

const app = express();
app.get("/", async (req, res) => {
  return res.send("API está no AR");
});

const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});
```

### server.js (com a rota `PATCH /pagar/:id`)

```javascript
import express from "express";
import { conexao } from "./banco.js";

const app = express();

app.get("/", async (req, res) => {
  return res.send("API está no AR");
});

app.patch("/pagar/:id", async (req, res) => {
  const { id } = req.params;
  const [linhas] = await conexao.query(
    "SELECT id, status FROM pedidos WHERE id = ?",
    [id],
  );
  const pedido_selecionado = linhas[0];

  if (!pedido_selecionado) {
    return res.status(404).json({ mensagem: "Pedido não encontrado." });
  }
  if (pedido_selecionado.status === "pago") {
    return res.status(409).json({ mensagem: "Pedido já está pago." });
  }
  if (pedido_selecionado.status === "cancelado") {
    return res.status(409).json({ mensagem: "Pedido já está cancelado." });
  }

  await conexao.query(
    `
      UPDATE pedidos SET status = "pago"
        WHERE id = ?
    `,
    [id],
  );
  return res
    .status(200)
    .json({ id, status: "pago", mensagem: "Pedido atualizado com sucesso" });
});

const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});
```

## Testes

### pedido.test.js

```javascript
import { test, before, after } from "node:test"
import assert from "node:assert"
import { conexao } from "./banco.js"

before(async ()=>{
  await conexao.query("UPDATE pedidos SET status = 'aberto' WHERE ID = 9")
})
after(()=> conexao.end())

const BASE_URL = "http://localhost:3000/pagar"

test("pedido aberto, sendo pago pela API", async ()=>{
  const requisicao = await fetch(`${BASE_URL}/9`, {method: "PATCH"})
  assert.equal(requisicao.status, 200)
  const pedido = await requisicao.json()
  assert.equal(pedido.status, "pago")
})

test("pedido que já está pago, não pode ser pago de novo", async ()=>{
  const requisicao = await fetch(`${BASE_URL}/7`, {method: "PATCH"})
  assert.equal(requisicao.status, 409)
})

test("pedido que não existe", async ()=>{
  const requisicao = await fetch(`${BASE_URL}/123`, {method: "PATCH"})
  assert.equal(requisicao.status, 404)
})
```
