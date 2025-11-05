# 🚀 Guia Rápido de Deploy - Questionário PID-5

Este guia mostra os passos essenciais para fazer deploy do projeto no GitHub e Vercel/Netlify.

---

## 📦 Passo 1: Baixar os Arquivos

Você já tem todos os arquivos necessários. Extraia o arquivo `.tar.gz` ou use os arquivos do projeto diretamente.

---

## 🔧 Passo 2: Preparar o Projeto Localmente (Opcional)

Se quiser testar localmente antes do deploy:

```bash
# Instalar dependências
pnpm install

# Configurar variáveis de ambiente (crie um arquivo .env)
# Veja a seção "Variáveis de Ambiente" abaixo

# Executar migrações do banco
pnpm db:push

# Iniciar servidor de desenvolvimento
pnpm dev
```

---

## 📤 Passo 3: Enviar para o GitHub

### 3.1 Criar repositório no GitHub

1. Acesse https://github.com/new
2. Nome do repositório: `questionario-pid5`
3. Visibilidade: **Public** ou **Private**
4. **NÃO** marque "Initialize with README"
5. Clique em **"Create repository"**

### 3.2 Fazer upload dos arquivos

**Opção A: Via linha de comando (recomendado)**

```bash
# Navegue até a pasta do projeto
cd questionario-pid5

# Inicializar Git
git init

# Adicionar todos os arquivos
git add .

# Fazer primeiro commit
git commit -m "Initial commit: Questionário PID-5"

# Adicionar repositório remoto (substitua SEU-USUARIO)
git remote add origin https://github.com/SEU-USUARIO/questionario-pid5.git

# Renomear branch para main
git branch -M main

# Enviar para GitHub
git push -u origin main
```

**Opção B: Via interface web do GitHub**

1. No repositório criado, clique em **"uploading an existing file"**
2. Arraste todos os arquivos da pasta do projeto
3. Clique em **"Commit changes"**

---

## 🌐 Passo 4: Deploy no Vercel (Recomendado)

### 4.1 Criar conta e importar projeto

1. Acesse https://vercel.com
2. Clique em **"Sign Up"** e escolha **"Continue with GitHub"**
3. No dashboard, clique em **"Add New..."** > **"Project"**
4. Selecione o repositório `questionario-pid5`
5. Clique em **"Import"**

### 4.2 Configurar build

Na tela de configuração:

- **Framework Preset**: Other
- **Build Command**: `pnpm build`
- **Output Directory**: `client/dist`
- **Install Command**: `pnpm install`
- **Root Directory**: (deixe em branco)

### 4.3 Configurar variáveis de ambiente

Clique em **"Environment Variables"** e adicione:

#### ⚠️ Variáveis OBRIGATÓRIAS:

```
DATABASE_URL = sua-url-do-banco-de-dados
JWT_SECRET = uma-chave-secreta-aleatoria-aqui
VITE_APP_TITLE = Questionário PID-5
VITE_APP_LOGO = /logo.png
```

#### 📊 Variáveis OPCIONAIS (Make.com):

```
MAKE_WEBHOOK_URL = https://hook.us1.make.com/xxxxxxxxxxxxx
```

**Importante**: Marque todas as variáveis para **Production**, **Preview** e **Development**

### 4.4 Fazer deploy

1. Clique em **"Deploy"**
2. Aguarde 2-5 minutos
3. Quando concluído, clique no link do projeto

---

## 🔵 Alternativa: Deploy no Netlify

### 4.1 Criar conta e importar projeto

1. Acesse https://netlify.com
2. Clique em **"Sign up"** e escolha **"GitHub"**
3. Clique em **"Add new site"** > **"Import an existing project"**
4. Escolha **"GitHub"** e selecione o repositório
5. Clique em **"Deploy site"**

### 4.2 Configurar build

- **Branch to deploy**: `main`
- **Build command**: `pnpm build`
- **Publish directory**: `client/dist`

### 4.3 Configurar variáveis de ambiente

1. Vá em **Site settings** > **Environment variables**
2. Adicione as mesmas variáveis do Vercel (veja seção 4.3)

### 4.4 Configurar redirecionamentos

Crie o arquivo `client/public/_redirects` com:

```
/*    /index.html   200
```

Faça commit e push:

```bash
git add client/public/_redirects
git commit -m "Add Netlify redirects"
git push
```

---

## 🗄️ Passo 5: Configurar Banco de Dados

Você precisa de um banco MySQL. Opções gratuitas:

### Opção 1: PlanetScale (Recomendado)

1. Acesse https://planetscale.com
2. Crie uma conta
3. Crie um novo database
4. Copie a **Connection String**
5. Adicione como variável `DATABASE_URL` no Vercel/Netlify

### Opção 2: Railway

1. Acesse https://railway.app
2. Crie um projeto MySQL
3. Copie a connection string
4. Adicione como `DATABASE_URL`

### Opção 3: Supabase

1. Acesse https://supabase.com
2. Crie um projeto
3. Use o PostgreSQL connection string
4. Adicione como `DATABASE_URL`

### Executar migrações

Após configurar o banco:

```bash
# Localmente (com DATABASE_URL no .env)
pnpm db:push

# Ou via Vercel CLI
vercel env pull
pnpm db:push
```

---

## 📊 Passo 6: Configurar Make.com (Opcional)

Para exportar respostas para Google Sheets:

1. Siga o guia completo em `MAKE_SETUP_GUIDE.md`
2. Copie a URL do webhook do Make
3. Adicione como variável `MAKE_WEBHOOK_URL` no Vercel/Netlify
4. Faça um novo deploy

---

## ✅ Verificação Final

Após o deploy, teste:

1. ✅ Acesse o site
2. ✅ Faça login com Google/Microsoft/Apple
3. ✅ Inicie o questionário
4. ✅ Preencha algumas questões
5. ✅ Verifique se o progresso é salvo
6. ✅ Envie o questionário completo
7. ✅ Verifique se os dados aparecem no Google Sheets (se configurado)

---

## 🔑 Variáveis de Ambiente Detalhadas

### DATABASE_URL
**Obrigatória** - String de conexão do banco MySQL/PostgreSQL

Exemplo:
```
mysql://usuario:senha@host:3306/database
```

### JWT_SECRET
**Obrigatória** - Chave secreta para assinar tokens JWT

Gere uma chave aleatória:
```bash
openssl rand -base64 32
```

### VITE_APP_TITLE
**Opcional** - Título do aplicativo (padrão: "Questionário PID-5")

### VITE_APP_LOGO
**Opcional** - URL do logo (padrão: "/logo.png")

### MAKE_WEBHOOK_URL
**Opcional** - URL do webhook do Make.com para exportar para Google Sheets

Exemplo:
```
https://hook.us1.make.com/xxxxxxxxxxxxx
```

---

## 🐛 Solução de Problemas

### Build falhou

**Erro**: `Cannot find module`
- **Solução**: Verifique se todas as dependências estão no `package.json`

### Erro de banco de dados

**Erro**: `Database connection failed`
- **Solução**: Verifique se `DATABASE_URL` está correta e o banco está acessível

### Página em branco após deploy

**Solução**: 
1. Verifique os logs no Vercel/Netlify
2. Confirme que `client/dist` está sendo gerado
3. Para Netlify, adicione o arquivo `_redirects`

### OAuth não funciona

**Solução**:
1. Configure o redirect URI no OAuth provider
2. Adicione: `https://seu-dominio.vercel.app/api/oauth/callback`

---

## 📚 Documentação Completa

- **README.md**: Visão geral do projeto
- **DEPLOY_GUIDE.md**: Guia detalhado de deploy
- **MAKE_SETUP_GUIDE.md**: Configuração do Make.com passo a passo

---

## 🎉 Pronto!

Seu Questionário PID-5 está no ar! 

**Próximos passos:**
1. Configure um domínio personalizado (opcional)
2. Configure o Make.com para exportar para Google Sheets
3. Teste todas as funcionalidades
4. Compartilhe o link com os usuários

---

**Precisa de ajuda?** Consulte os guias detalhados ou abra uma issue no GitHub!
