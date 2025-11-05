# Questionário PID-5

Aplicativo web para aplicação do Questionário PID-5 (Personality Inventory for DSM-5) com 220 afirmativas sobre personalidade.

## 🚀 Funcionalidades

- ✅ **Autenticação de usuários** via OAuth (Google, Microsoft, Apple)
- ✅ **220 questões do PID-5** com escala Likert de 5 pontos
- ✅ **Salvamento automático** do progresso a cada 10 segundos
- ✅ **Barra de progresso** dinâmica
- ✅ **Validação completa** antes do envio
- ✅ **Exportação automática** para Google Sheets (opcional)
- ✅ **Interface responsiva** e moderna
- ✅ **Banco de dados MySQL/TiDB** para armazenamento seguro

## 📋 Pré-requisitos

- Node.js 18+ e pnpm
- Conta no GitHub
- Conta no Vercel ou Netlify (para deploy)
- Conta Google Cloud (opcional, para integração com Google Sheets)

## 🛠️ Instalação Local

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/questionario-pid5.git
cd questionario-pid5
```

### 2. Instale as dependências

```bash
pnpm install
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```env
# Banco de dados (fornecido automaticamente pela plataforma Manus)
DATABASE_URL=mysql://...

# OAuth (fornecido automaticamente pela plataforma Manus)
JWT_SECRET=...
OAUTH_SERVER_URL=...
VITE_OAUTH_PORTAL_URL=...
VITE_APP_ID=...

# Configurações do app
VITE_APP_TITLE=Questionário PID-5
VITE_APP_LOGO=/logo.png

# Google Sheets (opcional)
GOOGLE_SHEETS_SPREADSHEET_ID=seu-spreadsheet-id
GOOGLE_SERVICE_ACCOUNT_EMAIL=seu-service-account@projeto.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

### 4. Execute as migrações do banco de dados

```bash
pnpm db:push
```

### 5. Inicie o servidor de desenvolvimento

```bash
pnpm dev
```

O aplicativo estará disponível em `http://localhost:3000`

## 📦 Deploy

### Deploy no Vercel

1. **Faça push do código para o GitHub**

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/seu-usuario/questionario-pid5.git
git push -u origin main
```

2. **Importe o projeto no Vercel**

- Acesse [vercel.com](https://vercel.com)
- Clique em "New Project"
- Importe o repositório do GitHub
- Configure as variáveis de ambiente (veja seção abaixo)
- Clique em "Deploy"

3. **Configure as variáveis de ambiente no Vercel**

No painel do Vercel, vá em Settings > Environment Variables e adicione:

```
DATABASE_URL
JWT_SECRET
OAUTH_SERVER_URL
VITE_OAUTH_PORTAL_URL
VITE_APP_ID
VITE_APP_TITLE
VITE_APP_LOGO
GOOGLE_SHEETS_SPREADSHEET_ID (opcional)
GOOGLE_SERVICE_ACCOUNT_EMAIL (opcional)
GOOGLE_PRIVATE_KEY (opcional)
```

### Deploy no Netlify

1. **Faça push do código para o GitHub** (mesmo processo acima)

2. **Importe o projeto no Netlify**

- Acesse [netlify.com](https://netlify.com)
- Clique em "Add new site" > "Import an existing project"
- Conecte com GitHub e selecione o repositório
- Configure o build:
  - Build command: `pnpm build`
  - Publish directory: `client/dist`
- Configure as variáveis de ambiente
- Clique em "Deploy"

## 🔧 Configuração do Google Sheets (Opcional)

A integração com Google Sheets permite exportar automaticamente todas as respostas do questionário para uma planilha.

### Passo 1: Criar projeto no Google Cloud

1. Acesse [Google Cloud Console](https://console.cloud.google.com)
2. Crie um novo projeto ou selecione um existente
3. Ative a **Google Sheets API**:
   - Menu > APIs & Services > Library
   - Busque por "Google Sheets API"
   - Clique em "Enable"

### Passo 2: Criar Service Account

1. Vá em **APIs & Services > Credentials**
2. Clique em **Create Credentials > Service Account**
3. Preencha os dados:
   - Nome: `questionario-pid5`
   - Descrição: `Service account para exportar respostas`
4. Clique em **Create and Continue**
5. Pule as permissões opcionais e clique em **Done**

### Passo 3: Gerar chave privada

1. Clique no Service Account criado
2. Vá na aba **Keys**
3. Clique em **Add Key > Create new key**
4. Selecione **JSON** e clique em **Create**
5. O arquivo JSON será baixado automaticamente

### Passo 4: Criar planilha e compartilhar

1. Crie uma nova planilha no [Google Sheets](https://sheets.google.com)
2. Renomeie a primeira aba para **"Respostas"**
3. Copie o **ID da planilha** da URL:
   ```
   https://docs.google.com/spreadsheets/d/[ID_AQUI]/edit
   ```
4. Clique em **Compartilhar**
5. Cole o email do Service Account (encontrado no arquivo JSON baixado)
6. Dê permissão de **Editor**
7. Clique em **Enviar**

### Passo 5: Configurar variáveis de ambiente

Adicione as seguintes variáveis no seu arquivo `.env` ou no painel do Vercel/Netlify:

```env
GOOGLE_SHEETS_SPREADSHEET_ID=id-da-sua-planilha
GOOGLE_SERVICE_ACCOUNT_EMAIL=email-do-service-account@projeto.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nSUA_CHAVE_PRIVADA_AQUI\n-----END PRIVATE KEY-----\n"
```

**Importante**: A chave privada deve estar entre aspas duplas e com as quebras de linha como `\n`.

### Passo 6: Configurar cabeçalhos da planilha

Após fazer login como administrador no aplicativo, você pode configurar automaticamente os cabeçalhos da planilha através da API ou manualmente:

**Manualmente**: Adicione os seguintes cabeçalhos na primeira linha da aba "Respostas":

```
ID | User ID | Nome Completo | Idade | Data de Conclusão | Questão 1 | Questão 2 | ... | Questão 220
```

## 📊 Estrutura do Banco de Dados

### Tabela: `users`
- `id`: ID do usuário
- `openId`: ID do OAuth
- `name`: Nome do usuário
- `email`: Email
- `role`: Papel (user/admin)

### Tabela: `questionnaire_responses`
- `id`: ID da resposta
- `userId`: ID do usuário
- `fullName`: Nome completo
- `age`: Idade
- `responses`: JSON com as 220 respostas
- `completedAt`: Data de conclusão

### Tabela: `questionnaire_drafts`
- `id`: ID do rascunho
- `userId`: ID do usuário
- `fullName`: Nome completo (opcional)
- `age`: Idade (opcional)
- `responses`: JSON com respostas parciais
- `lastSavedAt`: Última atualização

## 🎨 Tecnologias Utilizadas

- **Frontend**: React 19 + TypeScript + Tailwind CSS 4
- **Backend**: Express + tRPC 11
- **Banco de dados**: MySQL/TiDB com Drizzle ORM
- **Autenticação**: OAuth (Manus Auth)
- **UI Components**: shadcn/ui
- **Integração**: Google Sheets API

## 📝 Licença

Este projeto está sob a licença MIT.

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

## 📧 Suporte

Para dúvidas ou problemas, abra uma issue no GitHub.
