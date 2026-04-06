# 📘 Respostas
##  Middleware no Express

Middleware é tipo um “filtro” que roda antes da requisição chegar na rota. Ele serve pra tratar os dados.

Ele é importante porque o app mobile manda dados em JSON, e o Express não entende isso sozinho. Então a gente usa:

```js
app.use(express.json());
```

Assim dá pra acessar os dados em `req.body`.

---

##  NoSQL vs SQL

* **SQL**: estrutura fixa (tabelas), mais difícil mudar
* **NoSQL**: estrutura flexível (tipo JSON), mais fácil mudar

 Como o catálogo de livros pode mudar sempre, o **NoSQL é melhor**, porque dá menos trabalho.

---

##  Hashing com bcryptjs

Hashing transforma a senha em um código que não dá pra voltar ao original.

O bcrypt:

* Cria um hash seguro
* Adiciona proteção extra (salt)

 Se o banco vazar, ninguém vê as senhas reais.

---

##  .env e dotenv

O `.env` guarda coisas importantes tipo senha e chave da API.

O `dotenv` carrega isso no projeto.

 Isso é importante porque:

* Não expõe dados no GitHub
* Deixa o projeto mais seguro

---

##  Resumo

* Middleware ajuda a processar JSON
* NoSQL é melhor pra dados que mudam muito
* bcrypt protege senhas
* .env guarda dados sensíveis

------------------------------------------------------------

# 📘 Workflow de Signup (React Native + MongoDB)

Quando o usuário se cadastra no app (signup), acontece basicamente isso:

1. **Preenchimento do formulário (React Native)**
   O usuário digita:

* username
* email
* password

2. **Envio dos dados para o backend**
   O app envia esses dados em formato JSON pra API (Express).

3. **Recebimento no servidor**
   O backend usa `express.json()` pra entender os dados e acessar pelo `req.body`.

4. **Validação dos dados**
   O servidor verifica:

* se os campos estão preenchidos
* se o email já existe

5. **Criptografia da senha**
   A senha é protegida usando `bcryptjs`:

```js id="xk39dk"
const hash = await bcrypt.hash(password, 10);
```

6. **Salvar no MongoDB**
   Os dados são salvos no banco (com a senha criptografada).

7. **Resposta para o app**
   O servidor responde:

* sucesso (usuário criado)
  ou
* erro (ex: email já existe)

---

##  Resumo

O fluxo é:
App → API → valida → criptografa senha → salva no MongoDB → retorna resposta

---
