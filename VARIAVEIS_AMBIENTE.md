# 🔐 Variáveis de Ambiente - Questionário PID-5

Este documento lista todas as variáveis de ambiente necessárias para o funcionamento do aplicativo.

---

## ⚠️ Variáveis OBRIGATÓRIAS

### `DATABASE_URL`
**Descrição**: String de conexão do banco de dados MySQL ou PostgreSQL

**Formato**:
```
mysql://usuario:senha@host:porta/database
```

**Exemplos**:
- **PlanetScale**: `mysql://usuario:senha@host.us-east-3.psdb.cloud/database?sslaccept=strict`
- **Railway**: `mysql://root:senha@containers-us-west-1.railway.app:3306/railway`
- **Supabase**: `postgresql://postgres:senha@db.projeto.supabase.co:5432/postgres`

**Como obter**:
1. Crie um banco de dados em PlanetScale, Railway ou Supabase
2. Copie a connection string fornecida
3. Cole como valor desta variável

---

### `JWT_SECRET`
**Descrição**: Chave secreta para assinar tokens de autenticação JWT

**Formato**: String aleatória de pelo menos 32 caracteres

**Como gerar**:
```bash
# No terminal (Linux/Mac)
openssl rand -base64 32

# Ou use um gerador online
https://randomkeygen.com/
```

**Exemplo**:
```
JWT_SECRET=8f3a9b2c1d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u
```

---

## 🎨 Variáveis OPCIONAIS (Configuração do App)

### `VITE_APP_TITLE`
**Descrição**: Título do aplicativo exibido no navegador e interface

**Valor padrão**: `Questionário PID-5`

**Exemplo**:
```
VITE_APP_TITLE=Questionário PID-5 - Avaliação de Personalidade
```

---

### `VITE_APP_LOGO`
**Descrição**: URL ou caminho do logo do aplicativo

**Valor padrão**: `/logo.png`

**Exemplos**:
```
VITE_APP_LOGO=/logo.png
VITE_APP_LOGO=https://seusite.com/images/logo.png
```

---

## 📊 Variáveis OPCIONAIS (Integração Make.com)

### `MAKE_WEBHOOK_URL`
**Descrição**: URL do webhook do Make.com para exportar respostas para Google Sheets

**Formato**:
```
https://hook.us1.make.com/xxxxxxxxxxxxx
```

**Como obter**:
1. Siga o guia completo em `MAKE_SETUP_GUIDE.md`
2. Crie um cenário no Make.com
3. Adicione um módulo "Webhooks > Custom webhook"
4. Copie a URL gerada
5. Cole como valor desta variável

**Exemplo**:
```
MAKE_WEBHOOK_URL=https://hook.us1.make.com/abc123def456ghi789
```

---

## 📝 Como Configurar no Vercel

1. Acesse seu projeto no Vercel
2. Vá em **Settings** > **Environment Variables**
3. Para cada variável:
   - Clique em **"Add New"**
   - **Key**: Nome da variável (ex: `DATABASE_URL`)
   - **Value**: Valor da variável
   - **Environments**: Marque **Production**, **Preview** e **Development**
   - Clique em **"Save"**
4. Faça um novo deploy para aplicar as mudanças

---

## 📝 Como Configurar no Netlify

1. Acesse seu site no Netlify
2. Vá em **Site settings** > **Environment variables**
3. Clique em **"Add a variable"**
4. Para cada variável:
   - **Key**: Nome da variável (ex: `DATABASE_URL`)
   - **Value**: Valor da variável
   - **Scopes**: Marque todas as opções
5. Clique em **"Create variable"**
6. Faça um novo deploy

---

## 📝 Como Configurar Localmente

1. Crie um arquivo `.env` na raiz do projeto
2. Adicione as variáveis:

```env
DATABASE_URL=mysql://usuario:senha@host:3306/database
JWT_SECRET=sua-chave-secreta-aleatoria
VITE_APP_TITLE=Questionário PID-5
VITE_APP_LOGO=/logo.png
MAKE_WEBHOOK_URL=https://hook.us1.make.com/xxxxxxxxxxxxx
```

3. **IMPORTANTE**: O arquivo `.env` já está no `.gitignore` e NÃO será enviado para o GitHub

---

## ✅ Checklist de Configuração

Antes de fazer deploy, certifique-se de que:

- [ ] `DATABASE_URL` está configurada e o banco está acessível
- [ ] `JWT_SECRET` foi gerada (use `openssl rand -base64 32`)
- [ ] `VITE_APP_TITLE` está definido (ou use o padrão)
- [ ] `VITE_APP_LOGO` aponta para um logo válido (ou use o padrão)
- [ ] `MAKE_WEBHOOK_URL` está configurada (se quiser exportar para Google Sheets)
- [ ] Todas as variáveis foram adicionadas no Vercel/Netlify
- [ ] As variáveis estão marcadas para Production, Preview e Development

---

## 🔒 Segurança

**NUNCA**:
- ❌ Commite o arquivo `.env` no Git
- ❌ Compartilhe suas variáveis de ambiente publicamente
- ❌ Use a mesma `JWT_SECRET` em produção e desenvolvimento

**SEMPRE**:
- ✅ Use o `.gitignore` para excluir `.env`
- ✅ Gere uma nova `JWT_SECRET` para cada ambiente
- ✅ Use variáveis de ambiente no painel do Vercel/Netlify
- ✅ Mantenha backups seguros das suas credenciais

---

## 🆘 Solução de Problemas

### Erro: "Database connection failed"
**Causa**: `DATABASE_URL` incorreta ou banco inacessível

**Solução**:
1. Verifique se a URL está correta
2. Teste a conexão localmente
3. Confirme que o banco está ativo
4. Verifique se o IP do Vercel/Netlify está permitido (se houver firewall)

### Erro: "Invalid JWT token"
**Causa**: `JWT_SECRET` não configurada ou diferente entre ambientes

**Solução**:
1. Gere uma nova `JWT_SECRET`
2. Configure em todos os ambientes (local, preview, production)
3. Faça logout e login novamente

### Webhook não está enviando dados
**Causa**: `MAKE_WEBHOOK_URL` incorreta ou cenário desativado

**Solução**:
1. Verifique se a URL está correta
2. Confirme que o cenário está **ON** no Make.com
3. Teste o webhook manualmente
4. Verifique os logs do servidor

---

**Precisa de ajuda?** Consulte os guias detalhados ou abra uma issue no GitHub!
