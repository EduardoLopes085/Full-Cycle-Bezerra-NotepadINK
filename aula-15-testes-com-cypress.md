# AULA 15 - TESTES COM CYPRESS

## Link dos requisitos do projeto final

* <https://drive.google.com/file/d/1gbwzlQFKegTL-h_YP02fTjjZI9WBxLxJ/view?usp=sharing>

## Exemplo

### cypress/e2e/spec.cy.js

```javascript
describe("Saudação", ()=>{
  it("digitar o nome e ele ser cumprimentado", ()=>{
    cy.visit("/")
    cy.get("[data-cy='nome']").type("Abel")
    cy.get("[data-cy='enviar']").click()
    cy.get("[data-cy='resultado']")
        .should("be.visible")
        .and("have.text", "Olá Abel, seu baitola.")
  })

  it("pede para preencher o nome quando clicar no botão e o nome ainda está vazio", ()=>{
    cy.visit("/")
    cy.get("[data-cy='enviar']").click()
    cy.get("[data-cy='resultado']")
      .should("be.visible")
      .and("have.text", "Preencha seu nome, seu baitola.")
  })
})
```

### cypress.config.js

```javascript
import { defineConfig } from "cypress";

export default defineConfig({
  e2e: {
    baseUrl: "http://127.0.0.1:5500"
  },
});
```

### index.html

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Saudações em caro.</h1>
    <p>Escreva seu nome e clique no botão de enviar.</p>
    <form id="formulario">
        <label for="nome">Nome</label>
        <input type="text" name="nome" id="nome" placeholder="Digite seu nome" data-cy="nome">
        <button data-cy="enviar">Enviar</button>
    </form>
    <p id="resultado" data-cy="resultado"></p>
    <script src="./script.js"></script>
</body>
</html>
```

### script.js

```javascript
const formulario = document.querySelector("#formulario")
const nome = document.querySelector("#nome")
const resultado = document.querySelector("#resultado")

formulario.addEventListener("submit", (event)=>{
    event.preventDefault()
    const nome_digitado = nome.value.trim()
    if(nome_digitado === ""){
        resultado.textContent = "Preencha seu nome, seu baitola."
    }else{
        resultado.textContent = `Olá ${nome_digitado}, seu baitola.`
    }
})
```

### jsconfig.json

```jsonc
{
    "compilerOptions": {
        "types": ["cypress"]
    },
    "include": ["cypress/**/*.js"]
}
```

### package.json

```json
{
  "name": "cypress",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "module",
  "devDependencies": {
    "cypress": "^16.2.1"
  }
}
```

## ATIVIDADE

FAÇA UMA APLICAÇÃO WEB COM HTML + JS, QUE POSSUI UM FORMULÁRIO QUE ESPERA O USUÁRIO DIGITAR UMA IDADE.

QUANDO O USUÁRIO SUBMETER O FORMULÁRIO VAI APARECER NA TELA UMA MENSAGEM ESCRITA:

* MAIOR DE IDADE
* MENOR DE IDADE
* NÃO É POSSÍVEL CONSULTAR IDADE NEGATIVA
* SAI DAÍ MATUSALÉM, O LIMITE É 150 ANOS.
* PREENCHA UMA IDADE.
