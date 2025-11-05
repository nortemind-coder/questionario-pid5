# 📘 Guia Completo de Deploy - Questionário PID-5

Este guia fornece instruções passo a passo para fazer o deploy do Questionário PID-5 no GitHub e posteriormente no Vercel ou Netlify.

## 📋 Índice

1. [Preparação do Código](#1-preparação-do-código)
2. [Upload para GitHub](#2-upload-para-github)
3. [Deploy no Vercel](#3-deploy-no-vercel)
4. [Deploy no Netlify](#4-deploy-no-netlify)
5. [Configuração do Banco de Dados](#5-configuração-do-banco-de-dados)
6. [Configuração do Google Sheets](#6-configuração-do-google-sheets)
7. [Solução de Problemas](#7-solução-de-problemas)

---

## 1. Preparação do Código

### 1.1 Verificar arquivos necessários

Certifique-se de que os seguintes arquivos estão presentes:

```
questionario-pid5/
├── client/              # Frontend React
├── server/              # Backend Express
├── drizzle/             # Schema do banco
├── shared/              # Código compartilhado
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

### 1.2 Criar arquivo .gitignore

Se ainda não existir, crie um arquivo `.gitignore` na raiz do projeto:

```gitignore
# Dependencies
node_modules/
.pnpm-store/

# Environment variables
.env
.env.local
.env.production

# Build outputs
dist/
client/dist/
.next/
out/

# Logs
*.log
npm-debug.log*
pnpm-debug.log*

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Database
*.db
*.sqlite

# Temporary files
.cache/
temp/
tmp/
```

### 1.3 Verificar package.json

Certifique-se de que o `package.json` contém os scripts necessários:

```json
{
  "scripts": {
    "dev": "NODE_ENV=development tsx watch server/_core/index.ts",
    "build": "tsc && vite build",
    "start": "NODE_ENV=production node dist/server/_core/index.js",
    "db:push": "drizzle-kit generate && drizzle-kit migrate"
  }
}
```

---

## 2. Upload para GitHub

### 2.1 Criar repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Clique no botão **"+"** no canto superior direito
3. Selecione **"New repository"**
4. Preencha os dados:
   - **Repository name**: `questionario-pid5`
   - **Description**: `Questionário PID-5 - Personality Inventory for DSM-5`
   - **Visibility**: Public ou Private (sua escolha)
   - **NÃO** marque "Initialize with README" (já temos um)
5. Clique em **"Create repository"**

### 2.2 Inicializar Git localmente

Abra o terminal na pasta do projeto e execute:

```bash
# Inicializar repositório Git
git init

# Adicionar todos os arquivos
git add .

# Fazer primeiro commit
git commit -m "Initial commit: Questionário PID-5"

# Renomear branch para main
git branch -M main

# Adicionar repositório remoto (substitua SEU-USUARIO)
git remote add origin https://github.com/SEU-USUARIO/questionario-pid5.git

# Fazer push para GitHub
git push -u origin main
```

### 2.3 Verificar upload

1. Acesse seu repositório no GitHub
2. Verifique se todos os arquivos foram enviados
3. Confirme que o README.md está sendo exibido

---

## 3. Deploy no Vercel

### 3.1 Criar conta no Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **"Sign Up"**
3. Escolha **"Continue with GitHub"**
4. Autorize o Vercel a acessar sua conta GitHub

### 3.2 Importar projeto

1. No dashboard do Vercel, clique em **"Add New..."** > **"Project"**
2. Selecione o repositório `questionario-pid5`
3. Clique em **"Import"**

### 3.3 Configurar projeto

Na tela de configuração:

#### Framework Preset
- Selecione: **"Other"** ou **"Vite"**

#### Build & Development Settings
- **Build Command**: `pnpm build`
- **Output Directory**: `client/dist`
- **Install Command**: `pnpm install`

#### Root Directory
- Deixe em branco (raiz do projeto)

### 3.4 Configurar variáveis de ambiente

Clique em **"Environment Variables"** e adicione:

#### Variáveis obrigatórias:

```
DATABASE_URL = mysql://usuario:senha@host:3306/database
JWT_SECRET = sua-chave-secreta-aqui
OAUTH_SERVER_URL = https://api.manus.im
VITE_OAUTH_PORTAL_URL = https://manus.im/app-auth
VITE_APP_ID = seu-app-id
VITE_APP_TITLE = Questionário PID-5
VITE_APP_LOGO = /logo.png
```

#### Variáveis opcionais (Google Sheets):

```
GOOGLE_SHEETS_SPREADSHEET_ID = id-da-planilha
GOOGLE_SERVICE_ACCOUNT_EMAIL = email@projeto.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

**Importante**: 
- Marque todas as variáveis para **Production**, **Preview** e **Development**
- Para `GOOGLE_PRIVATE_KEY`, cole todo o conteúdo entre aspas duplas

### 3.5 Deploy

1. Clique em **"Deploy"**
2. Aguarde o build (2-5 minutos)
3. Quando concluído, clique no link do projeto

### 3.6 Configurar domínio personalizado (opcional)

1. Vá em **Settings** > **Domains**
2. Adicione seu domínio personalizado
3. Configure os DNS conforme instruções

---

## 4. Deploy no Netlify

### 4.1 Criar conta no Netlify

1. Acesse [netlify.com](https://netlify.com)
2. Clique em **"Sign up"**
3. Escolha **"GitHub"**
4. Autorize o Netlify

### 4.2 Importar projeto

1. No dashboard, clique em **"Add new site"** > **"Import an existing project"**
2. Escolha **"GitHub"**
3. Selecione o repositório `questionario-pid5`
4. Clique em **"Deploy site"**

### 4.3 Configurar build

Na tela de configuração:

- **Branch to deploy**: `main`
- **Build command**: `pnpm build`
- **Publish directory**: `client/dist`
- **Functions directory**: (deixe em branco)

### 4.4 Configurar variáveis de ambiente

1. Vá em **Site settings** > **Environment variables**
2. Clique em **"Add a variable"**
3. Adicione as mesmas variáveis do Vercel (seção 3.4)

### 4.5 Configurar redirecionamento para SPA

Crie um arquivo `client/public/_redirects` com o conteúdo:

```
/*    /index.html   200
```

Faça commit e push:

```bash
git add client/public/_redirects
git commit -m "Add Netlify redirects"
git push
```

### 4.6 Deploy

O Netlify fará o deploy automaticamente após o push.

---

## 5. Configuração do Banco de Dados

### 5.1 Opções de banco de dados

Você pode usar:

1. **PlanetScale** (MySQL gratuito)
2. **Railway** (PostgreSQL/MySQL)
3. **Supabase** (PostgreSQL)
4. **TiDB Cloud** (MySQL compatível)

### 5.2 Exemplo: PlanetScale

1. Acesse [planetscale.com](https://planetscale.com)
2. Crie uma conta
3. Crie um novo database
4. Copie a **Connection String**
5. Adicione como variável `DATABASE_URL` no Vercel/Netlify

### 5.3 Executar migrações

Após configurar o banco:

```bash
# Localmente
pnpm db:push

# Ou via Vercel CLI
vercel env pull
pnpm db:push
```

---

## 6. Configuração do Google Sheets

Siga o guia detalhado no [README.md](README.md#-configuração-do-google-sheets-opcional).

### Resumo rápido:

1. Criar projeto no Google Cloud
2. Ativar Google Sheets API
3. Criar Service Account
4. Baixar chave JSON
5. Criar planilha e compartilhar com o Service Account
6. Adicionar variáveis de ambiente

---

## 7. Solução de Problemas

### Erro: "Cannot find module"

**Solução**: Verifique se todas as dependências estão no `package.json`:

```bash
pnpm install
```

### Erro: "Database connection failed"

**Solução**: Verifique a variável `DATABASE_URL`:

```bash
# Teste localmente
echo $DATABASE_URL

# Ou no Vercel
vercel env pull
cat .env
```

### Erro: "Build failed"

**Solução**: Verifique os logs de build e certifique-se de que:

1. O comando de build está correto
2. Todas as variáveis de ambiente estão configuradas
3. Não há erros de TypeScript

### Erro: "OAuth redirect mismatch"

**Solução**: Configure o redirect URI correto:

1. No painel do OAuth provider
2. Adicione: `https://seu-dominio.vercel.app/manus-oauth/callback`

### Google Sheets não está exportando

**Solução**:

1. Verifique se as variáveis estão corretas
2. Confirme que a planilha foi compartilhada
3. Verifique os logs do servidor:

```bash
vercel logs
# ou
netlify logs
```

---

## 🎉 Conclusão

Seu Questionário PID-5 agora está no ar! 

### Próximos passos:

1. ✅ Teste todas as funcionalidades
2. ✅ Configure um domínio personalizado
3. ✅ Configure backups do banco de dados
4. ✅ Monitore os logs e erros
5. ✅ Adicione analytics (opcional)

### Links úteis:

- [Documentação Vercel](https://vercel.com/docs)
- [Documentação Netlify](https://docs.netlify.com)
- [Google Sheets API](https://developers.google.com/sheets/api)

---

**Precisa de ajuda?** Abra uma issue no GitHub!
