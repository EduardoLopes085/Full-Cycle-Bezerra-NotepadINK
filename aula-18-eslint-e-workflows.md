# AULA 18 - CRIANDO E INSTALANDO ESLINT, CONFIGURANDO WORKFLOWS

## Repositório

* <https://github.com/abelardojr0/GERACAO-BEZERRA-DEVOPS>

## Arquivos de configuração

### Variáveis de ambiente (`.env.example`)

```dotenv
# Conexão via pooler (usada pela API)
DATABASE_URL=
# Conexão direta, sem pooler (usada pelo migrate)
DIRECT_URL=
PORT=3001
```

### .dockerignore

```ignore
node_modules
coverage
test
.env
.env.*
!.env.example
```

### .gitignore

```ignore
.env
node_modules/
coverage/
```

## Corrigir "dependency api failed to start"

**Causa:** o `swagger-ui-express` saiu do `package.json`, mas o `api/src/app.js` ainda importa ele. Dentro do Docker a API cai ao iniciar.

### 1. Remover os pacotes (não editar o `package.json` à mão)

```bash
cd api
npm uninstall swagger-ui-express eslint @eslint/js globals
```

### 2. Em `api/src/app.js`, deixar assim

```javascript
import express from 'express';
import cors from 'cors';
import { listarProdutos } from './produtos.js';
import { verificarSaude } from './health.js';

export const app = express();

app.use(cors());

app.get('/produtos', listarProdutos);
app.get('/health', verificarSaude);

app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ erro: 'Erro interno do servidor' });
});
```

### 3. Apagar `api/src/openapi.js`

### 4. Testar

```bash
cd ..
docker compose down
docker compose up -d --build
```

* Abrir o front: <http://localhost:5173/>
* Abrir <http://localhost:3001/health>, que deve mostrar `{"ok":true}`.

## Configuração do ESLint

```javascript
import js from "@eslint/js"
import globals from "globals"

export default[
    {
        ignores: ["coverage/"]
    },
    js.configs.recommended,
    {
        files: ["app.js"],
        languageOptions: {
            globals: globals.browser
        }
    },
    {
        files: ["cypress/**/*.js"],
        languageOptions: {
            globals: {
                ...globals.browser,
                ...globals.mocha,
                cy: "readonly",
                Cypress: "readonly"
            }
        }
    },
    {
        rules:{
            "no-unused-vars": "warn",
            "eqeqeq": "error",
            "prefer-const": "error",
            "no-console": "warn"
        }
    }
]
```
