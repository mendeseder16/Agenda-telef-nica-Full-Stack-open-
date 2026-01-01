#Para implementar a aplicação Node.js que retorna uma lista fixa de entradas da agenda telefônica, siga os passos abaixo:

# Passo 1: Configuração do projeto

1. Crie uma nova pasta para o projeto e navegue até ela:
   ```bash
   mkdir phonebook-api
   cd phonebook-api
   ```

#2. Inicialize um novo projeto Node.js:
   ```bash
   npm init -y
   ```

3. Instale as dependências necessárias (Express):
   ```bash
   npm install express
   ```

4. Instale o nodemon para desenvolvimento:
   ```bash
   npm install --save-dev nodemon
   ```

# Passo 2: Estrutura do projeto

Crie um arquivo chamado `server.js` na pasta do projeto.

# Passo 3: Código do servidor

Adicione o seguinte código ao arquivo `server.js`:

```javascript
const express = require('express');
const app = express();
const port = 3001;

const persons = [
    { 
        "id": "1",
        "name": "Arto Hellas", 
        "number": "040-123456"
    },
    { 
        "id": "2",
        "name": "Ada Lovelace", 
        "number": "39-44-5323523"
    },
    { 
        "id": "3",
        "name": "Dan Abramov", 
        "number": "12-43-234345"
    },
    { 
        "id": "4",
        "name": "Mary Poppendieck", 
        "number": "39-23-6423122"
    }
];

app.get('/api/persons', (req, res) => {
    res.json(persons);
});

app.listen(port, () => {
    console.log(`Servidor rodando em http://localhost:${port}`);
});
```

### Passo 4: Scripts no `package.json`

Abra o arquivo `package.json` e adicione os scripts para iniciar a aplicação e para desenvolvimento:

```json
"scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
}
```

### Passo 5: Iniciando o servidor

1. Para iniciar o servidor em modo normal:
   ```bash
   npm start
   ```

2. Para iniciar o servidor em modo de desenvolvimento (com reinício automático):
   ```bash
   npm run dev
   ```

# Teste da API

Abra o seu navegador ou uma ferramenta como Postman e faça uma requisição GET para:

```
http://localhost:3001/api/persons
```

# Resultado esperado

Você deverá ver o seguinte JSON retornado:

```json
[
    { 
        "id": "1",
        "name": "Arto Hellas", 
        "number": "040-123456"
    },
    { 
        "id": "2",
        "name": "Ada Lovelace", 
        "number": "39-44-5323523"
    },
    { 
        "id": "3",
        "name": "Dan Abramov", 
        "number": "12-43-234345"
    },
    { 
        "id": "4",
        "name": "Mary Poppendieck", 
        "number": "39-23-6423122"
    }
]
```
