<!-- automacoes-n8n — BJR0drigues -->

<div align="center">

```
╔══════════════════════════════════════════════════════════════╗
║                                                              ║
║   >_  AUTOMACOES-N8N  //  Brayan J. Rodrigues                ║
║   ──────────────────────────────────────────────────────     ║
║   infra  : Docker · n8n self-hosted · Linux Mint             ║
║   apis   : Gemini AI · WhatsApp · Google Drive               ║
║   status : ██████████████████████  RUNNING                   ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

![Status](https://img.shields.io/badge/status-em_produção-e53935?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-self--hosted-0a0a0a?style=flat-square&logo=n8n&logoColor=e53935)
![Docker](https://img.shields.io/badge/Docker-0a0a0a?style=flat-square&logo=docker&logoColor=e53935)
![Gemini](https://img.shields.io/badge/Gemini_AI-0a0a0a?style=flat-square&logo=google-gemini&logoColor=e53935)

</div>

---

## `$ cat sobre.txt`

Coleção de workflows n8n rodando em **produção local via Docker** no Linux Mint. Cada workflow resolve um problema real de automação — nada de demo, tudo em uso diário.

A instância n8n roda self-hosted na porta `5678`, persistência em volume Docker, sem dependência de nuvem.

---

## `$ ls -la stack/`

| Componente | Tecnologia |
|------------|------------|
| Orquestração | n8n self-hosted |
| Infraestrutura | Docker + Docker Compose |
| IA generativa | Google Gemini AI (via API) |
| Mensageria | WhatsApp API (Evolution API) |
| Storage | Google Drive API |
| Base de conhecimento | Obsidian vault (leitura direta de arquivos) |
| OS host | Linux Mint 22 Cinnamon |

---

## `$ ps aux | grep workflows`

### 01 — Bom Dia Inteligente

```
Gatilho : Cron — todos os dias às 07:00
Fluxo   : Busca clima via API → gera mensagem personalizada com Gemini AI
           → formata com data, temperatura, dica do dia
           → envia via WhatsApp
Uso     : Mensagem matinal automatizada, tom adaptado ao clima do dia
```

### 02 — Vault Analyzer

```
Gatilho : Cron — semanal (domingo, 20:00)
Fluxo   : Lê estrutura do Obsidian vault (~/Documentos/Nextvault)
           → identifica notas sem links, MOCs desatualizados, nós soltos
           → analisa inconsistências com Gemini AI
           → gera relatório em markdown
           → envia resumo via WhatsApp
Uso     : Auditoria automática da base de conhecimento pessoal
```

### 03 — Drive Processor

```
Gatilho : Webhook manual (POST)
Fluxo   : Recebe ID de documento do Google Drive
           → lê conteúdo via Google Drive API
           → processa com Gemini AI (sumarização, extração, classificação)
           → salva resultado em novo documento no Drive
Uso     : Processamento on-demand de documentos da SME
```

---

## `$ cat requisitos.txt`

```bash
# dependências de infraestrutura
Docker >= 24.0
Docker Compose >= 2.0
n8n >= 1.0 (via imagem oficial)

# credenciais necessárias
GEMINI_API_KEY=       # Google AI Studio
EVOLUTION_API_URL=    # instância Evolution API para WhatsApp
EVOLUTION_API_KEY=    # chave da instância
GOOGLE_DRIVE_*=       # OAuth2 Google (client_id, client_secret, token)
```

---

## `$ tree workflows/`

```
workflows/
├── bom-dia/
│   ├── workflow.json     # exportado do n8n (sem credenciais)
│   └── README.md         # documentação detalhada do workflow
├── vault-analyzer/
│   ├── workflow.json
│   └── README.md
└── drive-processor/
    ├── workflow.json
    └── README.md
```

---

## `$ cat como-usar.txt`

```bash
# 1. subir a instância n8n
docker compose up -d

# 2. acessar o painel
http://localhost:5678

# 3. importar workflow
# Menu → Workflows → Import from file → selecionar workflow.json

# 4. configurar credenciais no painel do n8n
# (as credenciais NÃO estão nos arquivos exportados)

# 5. ativar o workflow
```

---

## `$ cat aviso.txt`

```
⚠  CREDENCIAIS OMITIDAS

Os arquivos workflow.json foram exportados sem credenciais.
Chaves de API, tokens OAuth e dados de conta não estão
incluídos neste repositório por segurança.

Configure as credenciais diretamente no painel do n8n
após importar o workflow.
```

---

<div align="center">

```
// automação não é sobre economizar tempo.
// é sobre fazer mais do que você conseguiria fazer sozinho.
```

</div>
