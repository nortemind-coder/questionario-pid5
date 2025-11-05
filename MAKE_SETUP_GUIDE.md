# 🔧 Guia de Configuração - Make.com + Google Sheets

Este guia mostra como configurar a integração **100% No/Low Code e GRATUITA** entre o Questionário PID-5 e o Google Sheets usando Make.com (antigo Integromat).

## 📋 O que você vai precisar

- ✅ Conta gratuita no [Make.com](https://make.com)
- ✅ Conta Google (para acessar o Google Sheets)
- ✅ A planilha já criada: [Link da planilha](https://docs.google.com/spreadsheets/d/1QCbJ58CwZ0VqVYHc3HKQ14kcMKtEFESBV9NpIaEA8dY/edit)

**Tempo estimado**: 10-15 minutos

---

## 🎯 Passo 1: Criar conta no Make.com

1. Acesse [make.com](https://make.com)
2. Clique em **"Sign up for free"**
3. Crie sua conta (pode usar Google, Facebook ou email)
4. Confirme seu email
5. Faça login no Make.com

**Plano gratuito**: 1.000 operações/mês (mais que suficiente!)

---

## 🔨 Passo 2: Criar novo cenário (Scenario)

1. No dashboard do Make, clique em **"Create a new scenario"**
2. Dê um nome: `Questionário PID-5 → Google Sheets`
3. Você verá uma tela em branco com um botão **"+"**

---

## 📡 Passo 3: Adicionar Webhook (Receber dados)

### 3.1 Adicionar módulo Webhook

1. Clique no botão **"+"** no centro da tela
2. Na busca, digite **"Webhooks"**
3. Selecione **"Webhooks"**
4. Escolha **"Custom webhook"**

### 3.2 Criar novo webhook

1. Clique em **"Add"** para criar um novo webhook
2. Dê um nome: `PID5 Responses`
3. Clique em **"Save"**
4. **IMPORTANTE**: Copie a URL que aparece (algo como: `https://hook.us1.make.com/xxxxxxxxxxxxx`)
5. Guarde essa URL - você vai precisar dela depois!

### 3.3 Determinar estrutura de dados

1. Clique em **"OK"** para fechar a configuração do webhook
2. O Make vai ficar esperando receber dados
3. **Deixe essa aba aberta** - voltaremos aqui em breve

---

## 📊 Passo 4: Preparar a planilha do Google Sheets

### 4.1 Abrir a planilha

1. Abra sua planilha: [Link](https://docs.google.com/spreadsheets/d/1QCbJ58CwZ0VqVYHc3HKQ14kcMKtEFESBV9NpIaEA8dY/edit)
2. Certifique-se de que existe uma aba chamada **"Respostas"** (ou crie uma)

### 4.2 Criar cabeçalhos

Na primeira linha da aba "Respostas", adicione os seguintes cabeçalhos:

| A | B | C | D | E | F | G | H | ... | HI |
|---|---|---|---|---|---|---|---|-----|-----|
| ID | User ID | Nome Completo | Idade | Email | Data | Questão 1 | Questão 2 | ... | Questão 220 |

**Dica**: Você pode usar esta fórmula para gerar os cabeçalhos das questões automaticamente:

1. Na célula G1, digite: `Questão 1`
2. Na célula H1, digite: `Questão 2`
3. Selecione G1:H1
4. Arraste o canto inferior direito até a coluna HI (questão 220)

Ou copie e cole esta linha completa:

```
ID	User ID	Nome Completo	Idade	Email	Data	Questão 1	Questão 2	Questão 3	Questão 4	Questão 5	Questão 6	Questão 7	Questão 8	Questão 9	Questão 10	Questão 11	Questão 12	Questão 13	Questão 14	Questão 15	Questão 16	Questão 17	Questão 18	Questão 19	Questão 20	Questão 21	Questão 22	Questão 23	Questão 24	Questão 25	Questão 26	Questão 27	Questão 28	Questão 29	Questão 30	Questão 31	Questão 32	Questão 33	Questão 34	Questão 35	Questão 36	Questão 37	Questão 38	Questão 39	Questão 40	Questão 41	Questão 42	Questão 43	Questão 44	Questão 45	Questão 46	Questão 47	Questão 48	Questão 49	Questão 50	Questão 51	Questão 52	Questão 53	Questão 54	Questão 55	Questão 56	Questão 57	Questão 58	Questão 59	Questão 60	Questão 61	Questão 62	Questão 63	Questão 64	Questão 65	Questão 66	Questão 67	Questão 68	Questão 69	Questão 70	Questão 71	Questão 72	Questão 73	Questão 74	Questão 75	Questão 76	Questão 77	Questão 78	Questão 79	Questão 80	Questão 81	Questão 82	Questão 83	Questão 84	Questão 85	Questão 86	Questão 87	Questão 88	Questão 89	Questão 90	Questão 91	Questão 92	Questão 93	Questão 94	Questão 95	Questão 96	Questão 97	Questão 98	Questão 99	Questão 100	Questão 101	Questão 102	Questão 103	Questão 104	Questão 105	Questão 106	Questão 107	Questão 108	Questão 109	Questão 110	Questão 111	Questão 112	Questão 113	Questão 114	Questão 115	Questão 116	Questão 117	Questão 118	Questão 119	Questão 120	Questão 121	Questão 122	Questão 123	Questão 124	Questão 125	Questão 126	Questão 127	Questão 128	Questão 129	Questão 130	Questão 131	Questão 132	Questão 133	Questão 134	Questão 135	Questão 136	Questão 137	Questão 138	Questão 139	Questão 140	Questão 141	Questão 142	Questão 143	Questão 144	Questão 145	Questão 146	Questão 147	Questão 148	Questão 149	Questão 150	Questão 151	Questão 152	Questão 153	Questão 154	Questão 155	Questão 156	Questão 157	Questão 158	Questão 159	Questão 160	Questão 161	Questão 162	Questão 163	Questão 164	Questão 165	Questão 166	Questão 167	Questão 168	Questão 169	Questão 170	Questão 171	Questão 172	Questão 173	Questão 174	Questão 175	Questão 176	Questão 177	Questão 178	Questão 179	Questão 180	Questão 181	Questão 182	Questão 183	Questão 184	Questão 185	Questão 186	Questão 187	Questão 188	Questão 189	Questão 190	Questão 191	Questão 192	Questão 193	Questão 194	Questão 195	Questão 196	Questão 197	Questão 198	Questão 199	Questão 200	Questão 201	Questão 202	Questão 203	Questão 204	Questão 205	Questão 206	Questão 207	Questão 208	Questão 209	Questão 210	Questão 211	Questão 212	Questão 213	Questão 214	Questão 215	Questão 216	Questão 217	Questão 218	Questão 219	Questão 220
```

---

## 📥 Passo 5: Adicionar módulo Google Sheets

Volte para o Make.com:

### 5.1 Adicionar segundo módulo

1. Clique no **"+"** que aparece depois do webhook
2. Na busca, digite **"Google Sheets"**
3. Selecione **"Google Sheets"**
4. Escolha a ação **"Add a Row"**

### 5.2 Conectar sua conta Google

1. Clique em **"Add"** ao lado de "Connection"
2. Clique em **"Sign in with Google"**
3. Escolha sua conta Google
4. Autorize o Make a acessar suas planilhas
5. Clique em **"Allow"**

### 5.3 Configurar a planilha

1. **Spreadsheet**: Selecione sua planilha (busque por "PID" ou cole o ID: `1QCbJ58CwZ0VqVYHc3HKQ14kcMKtEFESBV9NpIaEA8dY`)
2. **Sheet Name**: Digite `Respostas` (ou o nome da aba que você criou)
3. **Table contains headers**: Selecione **"Yes"**

### 5.4 Mapear os campos

Agora você precisa mapear cada campo do webhook para as colunas da planilha.

**IMPORTANTE**: Antes de mapear, precisamos enviar dados de teste do aplicativo para o webhook capturar a estrutura.

#### Enviar dados de teste:

1. **Deixe o Make aberto** nesta tela
2. Abra uma nova aba e acesse seu aplicativo
3. Faça login
4. Preencha o questionário (pode preencher apenas algumas questões para teste)
5. Clique em **"Enviar Respostas"**

#### Volte para o Make:

1. Você verá que o webhook recebeu os dados
2. Clique em **"OK"** no webhook
3. Agora, no módulo Google Sheets, você verá os campos disponíveis para mapear

#### Mapeamento dos campos:

Clique em cada campo da planilha e selecione o campo correspondente do webhook:

- **ID** → `id`
- **User ID** → `userId`
- **Nome Completo** → `fullName`
- **Idade** → `age`
- **Email** → `userEmail`
- **Data** → `completedAt`
- **Questão 1** → `questao_1`
- **Questão 2** → `questao_2`
- **Questão 3** → `questao_3`
- ... (continue até Questão 220)

**Dica**: Use a busca para encontrar rapidamente os campos `questao_1`, `questao_2`, etc.

---

## ✅ Passo 6: Salvar e ativar o cenário

1. Clique em **"OK"** no módulo Google Sheets
2. Clique em **"Save"** (ícone de disquete no canto inferior esquerdo)
3. **IMPORTANTE**: Clique no botão de **"ON"** para ativar o cenário

O cenário agora está ativo e funcionando! 🎉

---

## 🔗 Passo 7: Configurar o webhook no aplicativo

Agora você precisa adicionar a URL do webhook no aplicativo:

### 7.1 Copiar URL do webhook

1. No Make, clique no módulo **Webhooks**
2. Copie a URL completa (algo como: `https://hook.us1.make.com/xxxxxxxxxxxxx`)

### 7.2 Adicionar no aplicativo

**Se estiver usando o Manus:**

1. Vá em **Settings** > **Secrets**
2. Adicione uma nova variável:
   - **Key**: `MAKE_WEBHOOK_URL`
   - **Value**: Cole a URL do webhook

**Se estiver no Vercel/Netlify:**

1. Vá em **Settings** > **Environment Variables**
2. Adicione:
   - **Name**: `MAKE_WEBHOOK_URL`
   - **Value**: Cole a URL do webhook
3. Clique em **Save**
4. Faça um novo deploy

---

## 🧪 Passo 8: Testar a integração

1. Acesse seu aplicativo
2. Faça login
3. Preencha o questionário completo
4. Clique em **"Enviar Respostas"**
5. Aguarde a confirmação de envio
6. Abra sua planilha do Google Sheets
7. Verifique se uma nova linha foi adicionada com todos os dados!

---

## 📊 Visualizando os dados no Make

Para ver o histórico de execuções:

1. No Make, vá em **Scenarios**
2. Clique no seu cenário
3. Vá na aba **"History"**
4. Você verá todas as execuções com status de sucesso/erro

---

## ⚙️ Configurações avançadas (opcional)

### Adicionar filtros

Você pode adicionar filtros no Make para:
- Ignorar respostas de teste
- Validar dados antes de inserir
- Enviar notificações por email quando houver nova resposta

### Adicionar mais ações

Você pode adicionar mais módulos após o Google Sheets:
- **Email**: Enviar notificação por email
- **Slack**: Notificar em um canal do Slack
- **Airtable**: Duplicar dados em outra base
- **Google Drive**: Criar PDF com as respostas

---

## 🐛 Solução de problemas

### Webhook não está recebendo dados

**Solução**:
1. Verifique se a variável `MAKE_WEBHOOK_URL` está configurada corretamente
2. Verifique se o cenário está **ON** (ativado)
3. Veja os logs do servidor para confirmar que está enviando

### Dados não aparecem na planilha

**Solução**:
1. Verifique se o mapeamento dos campos está correto
2. Confirme que a aba se chama exatamente "Respostas"
3. Verifique se os cabeçalhos estão na linha 1
4. Veja o histórico de execuções no Make para identificar erros

### Erro "Invalid spreadsheet"

**Solução**:
1. Verifique se você tem permissão de edição na planilha
2. Tente desconectar e reconectar sua conta Google no Make
3. Certifique-se de que a planilha não foi deletada

### Limite de operações atingido

O plano gratuito do Make tem limite de 1.000 operações/mês.

**Solução**:
- Upgrade para plano pago (a partir de $9/mês)
- Ou use outra conta Make (não recomendado)

---

## 🎉 Pronto!

Sua integração está completa! Agora, toda vez que alguém enviar o questionário, os dados serão automaticamente exportados para o Google Sheets.

**Vantagens desta solução**:
- ✅ 100% No/Low Code
- ✅ Gratuito (até 1.000 respostas/mês)
- ✅ Sem necessidade de Google Cloud
- ✅ Fácil de configurar e manter
- ✅ Visual e intuitivo

---

## 📚 Recursos adicionais

- [Documentação do Make](https://www.make.com/en/help/tutorials)
- [Vídeos tutoriais](https://www.youtube.com/c/Makecom)
- [Comunidade Make](https://community.make.com/)

---

**Precisa de ajuda?** Abra uma issue no GitHub ou entre em contato!
