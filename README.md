# 📌 API CRUD People (React Native + JSON Server)

## 📖 Descrição

Este projeto é um aplicativo CRUD (Create, Read, Update, Delete) de pessoas.

Ele permite:

* ➕ Criar uma pessoa
* 📋 Listar pessoas
* ✏️ Editar uma pessoa
* ❌ Deletar uma pessoa

O projeto utiliza:

* React Native (frontend)
* JSON Server (backend fake API)

---

## ⚙️ Pré-requisitos

Antes de começar, você precisa ter instalado:

* Node.js
* npm ou yarn
* Expo CLI (se estiver usando React Native com Expo)

---

## 📁 Estrutura do Projeto

```
API-crud/
 ├── src/
 │   ├── servers/
 │   │   ├── peopleCrud.js
 │   │   ├── configApi.js
 │   │   ├── screens/
 │   │   │   ├── HomeScreens.js
 │   │   │   ├── AddEditScreen.js
 │   ├── styles/
 │   │   ├── styles.js
 ├── db.json
 ├── package.json
```

---

## 🚀 Como rodar o projeto

### 1️⃣ Instalar dependências

No terminal, dentro da pasta do projeto:

```
npm install
```

---

### 2️⃣ Rodar o backend (JSON Server)

```
npx json-server --watch db.json --port 3000
```

Se tudo estiver certo, acesse no navegador:

```
http://localhost:3000/people
```

---

### 3️⃣ Configurar API

No arquivo `configApi.js`:

```
export const API_URL = "http://localhost:3000";
```

⚠️ Se estiver usando celular/emulador:

```
export const API_URL = "http://SEU_IP:3000";
```

---

### 4️⃣ Rodar o app

Se for Expo:

```
npx expo start
```

Ou:

```
npm start
```

---

## 🔄 Como funciona

### 📥 Listar pessoas

* Tela: `HomeScreens`
* Usa função: `getPeople()`
* Faz requisição GET:

```
GET /people
```

---

### ➕ Criar pessoa

* Tela: `AddEditScreen`
* Usa função: `createPeople()`
* Faz requisição POST:

```
POST /people
```

---

### ✏️ Editar pessoa

* Tela: `AddEditScreen`
* Usa função: `updatePeople(id, data)`
* Faz requisição PUT:

```
PUT /people/:id
```

---

### ❌ Deletar pessoa

* Usa função: `deletePeople(id)`
* Faz requisição DELETE:

```
DELETE /people/:id
```

---

## 🧠 Lógica principal

* O app verifica se existe um `people` vindo da navegação
* Se existir → modo edição
* Se não → modo criação

```
if (people) {
  updatePeople(people.id, data);
} else {
  createPeople(data);
}
```

---

## 🐛 Possíveis erros

### ❌ ERR_CONNECTION_REFUSED

* Backend não está rodando
* Porta errada
* URL errada

✔️ Solução:

* Rodar JSON Server
* Conferir API_URL

---

### ❌ 404 Not Found

* ID inválido
* Endpoint errado

---

### ❌ Failed to fetch

* API fora do ar
* Problema de rede

---

## 📌 Exemplo de db.json

```
{
  "people": [
    {
      "id": 1,
      "firstName": "João",
      "lastName": "Silva",
      "email": "joao@email.com",
      "phone": "11999999999"
    }
  ]
}
```

---

## 📚 Conclusão

Este projeto é ideal para aprender:

* Consumo de API
* CRUD
* React Native
* Integração frontend + backend

---

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais.
