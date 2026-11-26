# AULA 17 - INTRODUÇÃO A DEVOPS: ESLINT, WORKFLOWS

## DESAFIO — API da Lojinha

Crie seu banco aqui: <https://neon.com/>

Desenvolva uma API de consulta de produtos usando Node.js, Express e PostgreSQL. Ela será a base para trabalharmos integração contínua e entrega contínua nas próximas etapas.

### 1. Preparação do projeto

* Criar o projeto Node.js dentro da pasta `api`.
* Usar módulos ES (`import` e `export`).
* Instalar `express` e `pg`.
* Criar um `.env.example` com os nomes das variáveis necessárias, sem credenciais.
* Adicionar `.env`, `node_modules/` e `coverage/` ao `.gitignore`.

### 2. Organização

Separar as responsabilidades nos seguintes arquivos:

* `app.js`: configurar o Express e registrar as rotas.
* `server.js`: iniciar o servidor na porta indicada por `PORT`, usando 3001 como padrão.
* `db.js`: disponibilizar um pool de conexões usando `DATABASE_URL`.
* `migrate.js`: preparar o banco usando `DIRECT_URL`.
* `produtos.js`: implementar a consulta dos produtos.
* `preco.js`: implementar a formatação de preço.
* `health.js`: implementar a verificação da conexão com o banco.

O `app.js` deve poder ser importado pelos testes sem iniciar o servidor automaticamente.

### 3. Banco de dados (migrate)

* Criar um script de preparação do banco, executável por comando.
* Criar a tabela `produtos`, caso ainda não exista, contendo:
  * `id`: inteiro, chave primária e gerado automaticamente.
  * `nome`: texto obrigatório e único.
  * `preco`: número decimal obrigatório, com duas casas decimais.
* Inserir os produtos iniciais: Caderno por 19.90, Caneta por 4.50 e Mochila por 89.90.
* Permitir executar esse script novamente sem duplicar os produtos.
* Encerrar a conexão ao terminar o script.

### 4. Funcionalidades da API

* Implementar `formatarPreco(valor)`, retornando, por exemplo, `"R$ 19,90"` para `19.9`.
* Criar `GET /produtos`, consultando os dados reais do PostgreSQL.
* Retornar os produtos ordenados por `id`, com os campos `id`, `nome` e `preco`.
* Retornar o preço formatado em reais.
* Permitir que o frontend de outra origem consulte a API.

Exemplo de um produto na resposta:

```json
{
  "id": 1,
  "nome": "Caderno",
  "preco": "R$ 19,90"
}
```

* Criar `GET /health`, executando uma consulta simples ao banco.
* Se a conexão funcionar, retornar status 200 e `{"ok": true}`.
* Se a conexão falhar, retornar status 503 e `{"ok": false}`.

### 5. Testes e verificação

* Criar testes unitários para `formatarPreco`, cobrindo pelo menos 19.9 e 4.5.
* Criar um teste de integração de `GET /produtos` usando banco real de testes.
* No teste de integração, verificar status 200, os três produtos e a formatação do preço.
* Encerrar o servidor e as conexões após os testes.
* Executar o lint e corrigir os erros encontrados.

### 6. Entrega

* Disponibilizar os comandos `npm start`, `npm run migrate`, `npm test`, `npm run test:integration` e `npm run lint`.
* Garantir que os comandos que precisam do banco recebam as variáveis de ambiente.
* Subir o projeto para um repositório GitHub.

---

## DESAFIO — Frontend da Lojinha

Crie uma página usando HTML, CSS e JavaScript para exibir os produtos fornecidos pelo backend do desafio anterior.

### 1. Estrutura da página

* Criar os arquivos `index.html`, `styles.css` e `app.js`.
* Definir o idioma da página como português.
* Adicionar o título "Lojinha".
* Criar uma lista inicialmente vazia para receber os produtos.
* Vincular o CSS e o JavaScript ao HTML.

### 2. Visual

* Centralizar o conteúdo e definir uma largura adequada para leitura.
* Escolher fonte, cores e espaçamentos.
* Garantir que os produtos sejam apresentados de forma legível.

### 3. Consumo da API

* Consultar `http://localhost:3001/produtos` usando `fetch`.
* Criar uma função `async` que busque e retorne os produtos.
* Verificar se a resposta HTTP indica sucesso.
* Converter a resposta para JSON.
* Criar os itens da lista dinamicamente.
* Mostrar o nome e o preço de cada produto usando `textContent`.
* Usar o preço já formatado recebido do backend.

Resultado esperado:

```
Lojinha

Caderno: R$ 19,90
Caneta: R$ 4,50
Mochila: R$ 89,90
```

### 4. Tratamento de falhas

* Tratar os erros da consulta usando `try/catch`.
* Mostrar uma mensagem na página quando não for possível carregar os produtos.
* Conferir esse comportamento com o backend desligado.

### 5. Teste E2E

Com frontend, backend e banco disponíveis:

* Criar um teste com Cypress que abra a página.
* Verificar que existem três produtos na lista.
* Verificar os nomes e os preços apresentados.
* Executar o teste e confirmar que passou.

**Critério de conclusão:** a página deve consumir os dados reais do backend, apresentar os três produtos, informar falhas de carregamento e passar no teste E2E.
