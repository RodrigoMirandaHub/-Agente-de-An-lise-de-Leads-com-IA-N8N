# 🤖 Agente de Análise de Leads com IA + N8N

> Automação completa de qualificação de leads usando Inteligência Artificial, N8N, Google Sheets e uma interface web profissional.

---
<img width="1230" height="571" alt="1" src="https://github.com/user-attachments/assets/4361a3fc-e0ac-4d07-9acd-bad7418984c7" />
<img width="627" height="794" alt="2" src="https://github.com/user-attachments/assets/3edce196-a15b-4f68-be3a-f0541390d021" />
<img width="1378" height="862" alt="3" src="https://github.com/user-attachments/assets/c5c6393a-2065-4336-9cd4-a97acc47fe50" />

## 📌 Sobre o Projeto

Este projeto é um **agente de IA totalmente automatizado** que recebe dados de leads comerciais, analisa o potencial de cada um usando um modelo de linguagem (LLM), classifica como **QUENTE 🔥**, **MORNO 🌡️** ou **FRIO ❄️**, e salva os resultados em tempo real no Google Sheets — tudo sem intervenção manual.

Desenvolvido como projeto de portfólio para demonstrar habilidades em:
- Automação com N8N
- Integração com APIs REST e Webhooks
- Uso de modelos de IA (LLM) em fluxos de trabalho reais
- Desenvolvimento de interfaces web funcionais

---

## 🏗️ Arquitetura do Projeto

```
Formulário HTML
      │
      ▼
 Webhook (N8N)
      │
      ▼
Basic LLM Chain
(Groq + LLaMA 3.1)
      │
      ▼
 Google Sheets  ◄────── Dashboard HTML
  (banco de dados)      (leitura via API)
```

### Fluxo completo:
1. 👤 Usuário preenche o formulário com dados do lead (nome, cidade, valor)
2. 📡 N8N recebe via Webhook e aciona o agente de IA
3. 🧠 IA analisa o perfil e retorna classificação em JSON
4. 📊 Resultado é salvo automaticamente no Google Sheets com timestamp
5. 📈 Dashboard atualiza os dados em tempo real

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| **N8N** | Orquestração do workflow de automação |
| **Groq API** | Provedor do modelo de linguagem (gratuito) |
| **LLaMA 3.1 8B** | Modelo de IA para análise dos leads |
| **Google Sheets** | Banco de dados e armazenamento dos resultados |
| **Google Sheets API** | Leitura dos dados pelo dashboard |
| **HTML / CSS / JS** | Interface do formulário e dashboard |
| **Webhook** | Canal de entrada dos dados no N8N |

---

## 📁 Estrutura do Projeto

```
📦 agente-analise-leads
 ┣ 📄 analisador_leads.html   → Formulário de envio de leads
 ┣ 📄 dashboard_leads.html    → Dashboard com gráficos e tabela
 ┗ 📄 README.md               → Documentação do projeto
```

---

## ⚙️ Como Funciona o Agente de IA

O agente recebe os dados do lead e usa o seguinte contexto para análise:

```
Contexto do negócio:
- Produto: Software de automação empresarial
- Ticket médio: R$ 5.000
- Leads abaixo de R$ 4.000  → FRIO ❄️
- Leads entre R$ 4.000 e R$ 8.000 → MORNO 🌡️
- Leads acima de R$ 8.000 → QUENTE 🔥
```

### Exemplo de resposta da IA:
```json
{
  "classificacao": "QUENTE",
  "score": 85,
  "motivo": "Valor acima do ticket médio e da faixa de R$ 8.000",
  "acao_recomendada": "Contate o cliente para discutir oferta personalizada"
}
```

---

## 📊 Dashboard

O dashboard consome os dados direto do Google Sheets via API e exibe:

- 🃏 **Cards de resumo** — Total, Quente, Morno e Frio
- 🍩 **Gráfico de donut** — Distribuição percentual por classificação
- 📊 **Gráfico de barras** — Top 5 leads por valor
- 🔍 **Filtros interativos** — Filtragem por classificação com um clique
- 📋 **Tabela completa** — Todos os leads com score, motivo e data/hora
- 🔄 **Atualização em tempo real** — Botão para buscar novos dados

---

## 🚀 Como Executar Localmente

### Pré-requisitos
- Node.js v18 ou superior
- Conta no [Groq](https://console.groq.com) (gratuito)
- Conta Google com acesso ao Google Sheets

### 1. Instalar o N8N
```bash
npm install -g n8n
```

### 2. Iniciar o N8N
```bash
n8n start
```
Acesse: `http://localhost:5678`

### 3. Configurar o Workflow no N8N

Monte o seguinte fluxo:

```
Webhook (POST) → Basic LLM Chain → Google Sheets
                      │
                 Groq Chat Model
                 (llama-3.1-8b-instant)
```

**Configurações do Basic LLM Chain:**
- Source for Prompt: Define below
- Prompt: `{{ $json.body.nome }} de {{ $json.body.cidade }} com valor R$ {{ $json.body.valor }}`
- System Message: (cole o prompt de análise de leads)

**Configurações do Google Sheets:**
- Operation: Append or Update Row
- Colunas: nome, cidade, valor, classificacao, score, motivo, acao_recomendada, data_hora

### 4. Atualizar a URL do Webhook

No arquivo `analisador_leads.html`, localize e atualize:
```javascript
const WEBHOOK = 'http://localhost:5678/webhook/SEU-ID-AQUI';
```

No arquivo `dashboard_leads.html`, localize e atualize:
```javascript
const API_KEY  = 'SUA-GOOGLE-API-KEY';
const SHEET_ID = 'SEU-SHEET-ID';
```

### 5. Ativar o Workflow

No N8N, ative o toggle **"Active"** no canto superior direito.

### 6. Abrir os arquivos HTML

Abra `analisador_leads.html` e `dashboard_leads.html` diretamente no navegador.

---

## 🔑 Variáveis necessárias

| Variável | Onde obter |
|---|---|
| `GROQ_API_KEY` | [console.groq.com](https://console.groq.com) |
| `GOOGLE_API_KEY` | [console.cloud.google.com](https://console.cloud.google.com) |
| `SHEET_ID` | URL da sua planilha Google Sheets |
| `WEBHOOK_URL` | Gerado automaticamente pelo N8N |

---

## 📸 Screenshots

### Formulário de Análise
> Interface limpa para envio de leads com feedback visual em tempo real.

### Dashboard
> Visão completa com gráficos, filtros e tabela interativa alimentada pelo Google Sheets.

---

## 💡 Aprendizados e Desafios

- ✅ Configuração de Webhooks em modo produção no N8N
- ✅ Integração entre N8N e modelos de IA via API Groq
- ✅ Parsing de respostas JSON de LLMs com regex
- ✅ Autenticação OAuth2 com Google Sheets no N8N
- ✅ Consumo de APIs externas diretamente em HTML puro
- ✅ Deploy de workflow em modo produção (sempre ativo)

---

## 🔮 Próximas Melhorias

- [ ] Notificação automática no Telegram para leads QUENTE
- [ ] Relatório semanal automático por e-mail
- [ ] Score ponderado por cidade e segmento
- [ ] Integração com CRM (HubSpot, Pipedrive)
- [ ] Deploy em nuvem (Railway, Render)

---

## 👤 Autor

**Rodrigo Miranda**
- 🎨 Designer de Thumbnails
- 🤖 Especialista em Automação com IA
- 🛒 [Fiverr](https://fiverr.com)
- 🌐 [Portfólio]([https://sites.google.com](https://sites.google.com/view/rodrigo-mirandadesign/p%C3%A1gina-inicial))

---
https://www.linkedin.com/in/rodrigo-h-miranda/
## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar e adaptar.

---

> 💬 *"Automação não substitui pessoas — libera pessoas para fazerem o que importa."*
