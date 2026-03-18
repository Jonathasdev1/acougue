# 🥩 Zé das Carnes - Delivery de Carnes Frescas

O **Zé das Carnes** é um sistema completo de delivery de carnes, inspirado no funcionamento de aplicativos como o Zé Delivery. O projeto inclui um aplicativo mobile para clientes, uma API backend robusta e um painel administrativo para gerenciamento de pedidos e estoque.

## 🚀 Estrutura do Projeto

- `/mobile-app`: Aplicativo desenvolvido em **React Native** (Expo).
- `/backend`: API REST desenvolvida em **Node.js** com **Express**.
- `/database`: Schema do banco de dados **PostgreSQL**.
- `/docs`: Documentação adicional.

---

## 🛠️ Tecnologias Utilizadas

- **Frontend Mobile:** React Native, Expo, React Navigation, Axios.
- **Backend:** Node.js, Express, JWT (Autenticação), Bcrypt (Segurança).
- **Banco de Dados:** PostgreSQL.

---

## ⚙️ Como Instalar e Rodar

### Pré-requisitos
- **Node.js 20 LTS** (recomendado para compatibilidade com Expo SDK 50).
- **PostgreSQL** rodando localmente na porta configurada no `.env`.

### 1. Banco de Dados
1. Certifique-se de ter o **PostgreSQL** instalado.
2. Crie um banco de dados chamado `ze_das_carnes`.
3. Execute o script SQL localizado em `/database/schema.sql` para criar as tabelas e inserir dados iniciais.

### 2. Backend (API)
1. Acesse a pasta do backend: `cd backend`.
2. Instale as dependências: `npm install` (no PowerShell, se necessário use `npm.cmd install`).
3. Configure o arquivo `.env` com suas credenciais do banco de dados.
4. Inicie o servidor: `npm start` ou `npm run dev` (com nodemon).
   - A API rodará por padrão em `http://localhost:3000`.

### 3. Aplicativo Mobile
1. Acesse a pasta do aplicativo: `cd mobile-app`.
2. Instale as dependências: `npm install` (no PowerShell, se necessário use `npm.cmd install`).
3. Certifique-se de que o endereço da API no arquivo `src/services/api.js` aponta para o IP correto da sua máquina.
4. Inicie o Expo: `npx expo start`.
5. Use o aplicativo **Expo Go** no seu celular para testar.

---

## 🖥️ Painel Administrativo
O painel administrativo é uma interface web simples para gerenciar o negócio.
1. Com o backend rodando, abra o arquivo `backend/admin/index.html` no seu navegador.
2. Você poderá visualizar pedidos, alterar status de entrega e cadastrar novos produtos.

---

## 📞 Informações de Contato do Negócio
- **WhatsApp:** (12) 99130-7272
- **E-mail:** jonathasnetto16@gmail.com
- **Chave PIX:** 33882202807

---

## 📝 Notas de Desenvolvimento
- Todo o código foi comentado para facilitar a manutenção.
- O sistema de estoque reduz automaticamente a quantidade disponível ao finalizar um pedido.
- A autenticação é feita via JWT, garantindo segurança nas transações.

---
*Desenvolvido de forma profissional e organizada para o Zé das Carnes.*
