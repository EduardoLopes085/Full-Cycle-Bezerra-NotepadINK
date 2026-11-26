# AULA 16 - TESTES COM CYPRESS (fixtures e support) E APRESENTAÇÃO DO MVP

## Instalações e comandos

```bash
npm init -y
npm install -D cypress
```

```bash
npx cypress open
```

## Aplicação

### index.html

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login com Cypress</title>
</head>
<body>
    <h1>Login</h1>
    <p>Insira seu e-mail e sua senha para realizar o login.</p>
    <form id="formulario">
        <div>
            <label for="email">E-Mail</label>
            <input type="email" id="email" name="email" data-cy="email" placeholder="example@email.com">
        </div>
        <p id="error_email" data-cy="error-email"></p>
        <div>
            <label for="senha">Senha</label>
            <input type="password" id="senha" name="senha" data-cy="senha" placeholder="******************">
        </div>
        <p id="error_senha" data-cy="error-senha"></p>
        <button data-cy="entrar">Entrar</button>
    </form>
    <p id="resultado" data-cy="resultado"></p>
    <script src="./script.js"></script>
</body>
</html>
```

### script.js

```javascript
const formulario = document.querySelector("#formulario")
const email = document.querySelector("#email")
const error_email = document.querySelector("#error_email")
const senha = document.querySelector("#senha")
const error_senha = document.querySelector("#error_senha")
const resultado = document.querySelector("#resultado")

const EMAIL_CORRETO = "teste@gmail.com"
const SENHA_CORRETA = "123"

formulario.addEventListener("submit", (event)=>{
    event.preventDefault()
    error_email.textContent = ""
    error_senha.textContent = ""
    resultado.textContent = ""
    const email_digitado = email.value.trim()
    const senha_digitada = senha.value.trim()

    if(email_digitado === ""){
        error_email.textContent = "Preencha um e-mail."
        error_email.style.color = 'red'
        return
    }

    if(senha_digitada === ""){
        error_senha.textContent = "Preencha uma senha."
        error_email.style.color = 'red'
        return
    }

    if(email_digitado === EMAIL_CORRETO && senha_digitada === SENHA_CORRETA){
        resultado.textContent = "Login realizado com sucesso."
        resultado.style.color = "green"
    }else{
        resultado.textContent = "E-mail ou Senha incorretos."
        resultado.style.color = "red"
    }
})
```

## Cypress

### jsconfig.json

```json
{
    "compilerOptions":{
        "types": ["cypress"]
    },
    "include": ["cypress/**/*.js"]
}
```

### login.cy.js

```javascript
describe("Login", ()=>{
    
    beforeEach(()=>{
        cy.visit("/")
    })
    
    it("Login efetuado com sucesso.", ()=>{
        cy.fixture("usuario").then((minhas_venta)=>{
            cy.preencherFormulario(minhas_venta.email, minhas_venta.senha)
            cy.get("[data-cy='resultado']")
            .should("be.visible")
            .and("have.text", "Login realizado com sucesso.")
        })
    })

    it("Login com dados errados.", ()=>{
        cy.get("[data-cy='email']").type("testa@gmail.com")
        cy.get("[data-cy='senha']").type("1234")
        cy.get("[data-cy='entrar']").click()
        cy.get("[data-cy='resultado']")
        .should("be.visible")
        .and("have.text", "E-mail ou Senha incorretos.")
    })

    it("Login sem digitar o email.", ()=>{
        cy.get("[data-cy='senha']").type("1234")
        cy.get("[data-cy='entrar']").click()
        cy.get("[data-cy='error_email']")
        .should("be.visible")
        .and("have.text", "Preencha um e-mail.")
    })

    it("Login sem digitar a senha.", ()=>{
        cy.get("[data-cy='email']").type("teste@gmail.com")
        cy.get("[data-cy='entrar']").click()
        cy.get("[data-cy='error_senha']")
        .should("be.visible")
        .and("have.text", "Preencha uma senha.")
    })
})
```

### fixtures/usuario.json

```json
{
    "email": "teste@gmail.com",
    "senha": "123",
    "senha_errada": "1234"
}
```

### support/commands.js

```javascript
Cypress.Commands.add("preencherFormulario", (email, senha)=>{
    cy.get("[data-cy='email']").type(email)
    cy.get("[data-cy='senha']").type(senha)
    cy.get("[data-cy='entrar']").click()
})
```
