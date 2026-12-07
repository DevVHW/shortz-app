# 🎬 Shortz

Rede social de vídeos curtos, no estilo TikTok/Reels, feita com Node.js, Express, EJS e MySQL.
Os usuários criam conta, publicam vídeos, curtem e comentam.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=black)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

## ✨ Funcionalidades

- **Cadastro e login** com senha criptografada (bcrypt) e sessão
- **Feed** de vídeos
- **Upload de vídeos** com thumbnail (Multer)
- **Player com streaming** por partes (HTTP Range), sem precisar baixar o vídeo inteiro
- **Curtidas** (curtir/descurtir) e **comentários**
- **Perfil** público do usuário com foto, bio e vídeos, e página para editar o perfil
- Mensagens de aviso (flash) para erros e sucesso

## 🛠️ Tecnologias

- **Node.js + Express** — servidor e rotas
- **EJS + express-ejs-layouts** — páginas renderizadas no servidor
- **Sequelize + MySQL** — banco de dados (as tabelas são criadas automaticamente ao iniciar)
- **bcryptjs** — hash de senhas
- **express-session + connect-flash** — sessão e mensagens
- **Multer** — upload de arquivos

## 📁 Estrutura do projeto

```
shortz-app/
├── bin/www            inicia o servidor
├── app.js             configuração do Express
├── config/            conexão com o banco e relacionamentos
├── modules/           código organizado por funcionalidade
│   ├── user/          cadastro, login e perfil
│   ├── video/         upload, feed e streaming
│   ├── like/          curtidas
│   └── comment/       comentários
│                      (cada um com Model, Service, Controller e Routes)
├── views/             páginas, layouts e partes do EJS
└── public/            CSS e arquivos enviados (vídeos, capas, fotos)
```

## ▶️ Como rodar localmente

Pré-requisitos: **Node.js** e **MySQL** instalados.

```bash
# 1. Clone o repositório
git clone https://github.com/DevVHW/shortz-app.git
cd shortz-app

# 2. Instale as dependências
npm install
```

3. Crie um banco vazio no MySQL (ex.: `CREATE DATABASE shortz;`).
4. Crie um arquivo `.env` na raiz:

```env
DB_NAME=shortz
DB_USER=root
DB_PASSWORD=sua_senha
DB_HOST=localhost
DB_PORT=3306
SESSION_SECRET=uma_frase_secreta_qualquer
```

5. Inicie o servidor:

```bash
npm run dev   # com nodemon (recarrega ao salvar)
# ou
npm start
```

Acesse **http://localhost:3000**.

## 🗺️ Principais rotas

| Método | Rota | O que faz |
|---|---|---|
| GET/POST | `/register` | Cadastro |
| GET/POST | `/login` | Login |
| GET | `/logout` | Sair |
| GET | `/feed` | Feed de vídeos |
| GET/POST | `/upload` | Enviar vídeo |
| GET | `/video/:id` | Página do vídeo |
| GET | `/video/:id/stream` | Streaming do vídeo |
| POST | `/video/:videoId/toggle-like` | Curtir/descurtir |
| GET/POST | `/video/:videoId/comment(s)` | Listar/enviar comentários |
| GET | `/profile/:username` | Perfil público |
| GET/POST | `/profile/edit` | Editar perfil |

## 👤 Autor

Feito por **Victhor Hugo** — [GitHub](https://github.com/DevVHW) · [Portfólio](https://devvh.com)
