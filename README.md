<!-- automacoes-n8n — case de AI Automation · BJR0drigues -->

<div align="center">

<img width="100%" src="https://raw.githubusercontent.com/BJR0drigues/BJR0drigues/main/assets/banner.svg" alt="Brayan J. Rodrigues" />

# `automacoes-n8n`

**Automação e IA aplicada em produção — com n8n, self-hosted em Docker.**

![Status](https://img.shields.io/badge/status-em_produção-e53935?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-self--hosted-0a0a0a?style=flat-square&logo=n8n&logoColor=e53935)
![Docker](https://img.shields.io/badge/Docker-0a0a0a?style=flat-square&logo=docker&logoColor=e53935)
![Gemini](https://img.shields.io/badge/Gemini_AI-0a0a0a?style=flat-square&logo=google-gemini&logoColor=e53935)
![WhatsApp](https://img.shields.io/badge/WhatsApp-0a0a0a?style=flat-square&logo=whatsapp&logoColor=e53935)

</div>

---

## `$ cat resumo.txt`

Coleção de **workflows n8n que rodam de verdade** — não são demos. Uma instância n8n
self-hosted em Docker orquestra automações que integram **IA generativa (Gemini)**,
**WhatsApp** (Evolution API), **APIs públicas** e o **sistema de arquivos** — de briefings
matinais a um agente que envia planilhas e uma IA que organiza uma base de conhecimento sozinha.

> **O que este repositório prova:** que eu desenho, construo e mantenho automação
> com IA em produção — integrando sistemas que não foram feitos pra conversar entre si,
> com atenção a segurança (credenciais fora do código) e a operação (self-hosted, sem lock-in).

---

## `$ ls -la stack/`

| Camada | Tecnologia |
|--------|-----------|
| Orquestração | **n8n** self-hosted (imagem oficial) |
| Infraestrutura | **Docker** + Docker Compose, volume persistente |
| IA generativa | **Google Gemini** (classificação, geração, roteamento) |
| Mensageria | **WhatsApp** via Evolution API |
| Dados | Excel/`.xlsx`, JSON, sistema de arquivos montado |
| Padrões | Sub-workflow como *tool* de agente de IA, Code nodes (JS), branching, cron, webhook |
| Host | Linux (Docker), timezone `America/Sao_Paulo` |

---

## `$ ps aux | grep workflows`

Três workflows reais deste repositório — cada um com o **JSON importável** (sanitizado) e a documentação do fluxo em [`workflows/`](workflows/).

### ⭐ 01 — [Excel → WhatsApp](workflows/excel-para-whatsapp/) · *tool de agente de IA*

Ferramenta reutilizável **chamada por um agente de IA**: recebe uma planilha, filtra as
linhas relevantes e devolve o resultado no WhatsApp — como **texto** (até 15 linhas) ou como
**arquivo `.xlsx`** quando é grande demais.

```
[Trigger: chamado pelo Agente de IA]
      → baixa a planilha (.xlsx)   → lê as linhas (Extract from File)
      → filtra e monta a tabela (Code)
      → IF "cabe como texto?"  ─ sim → envia tabela no WhatsApp (texto)
                               └ não → gera .xlsx filtrado → envia arquivo no WhatsApp
      → devolve a resposta ao agente
```
**Prova:** padrão *agent-as-tool*, Code nodes, branching condicional, conversão de arquivo, integração WhatsApp. *(9 nós)*

### 02 — [Briefing Matinal](workflows/bom-dia/) · *cron + API + IA*

Todo dia às **06:00** monta um briefing com o clima real de Planaltina-GO e envia no WhatsApp.

```
[Cron 06:00] → clima real (wttr.in) → Code monta o briefing → envia no WhatsApp
```
**Prova:** agendamento, consumo de API pública, transformação de dados, entrega automática. *(4 nós)*

### 03 — [Tálamo — Roteador de Notas](workflows/talamo-roteador/) · *IA que organiza sozinha*

A cada **30 min** varre o inbox de um vault Obsidian; o **Gemini classifica cada nota** e
decide a pasta de destino; o workflow move o arquivo e atualiza o estado.

```
[Cron 30min] → lista arquivos do inbox → Gemini decide a pasta (Router)
             → move o arquivo → atualiza estado
```
**Prova:** IA como classificador/roteador, operações de arquivo, automação de PKM sem intervenção. *(5 nós)*

---

## `$ cat como-rodar.txt`

```bash
# 1. subir a instância n8n
cp .env.example .env      # preencha as variáveis (nada de chave no git)
docker compose up -d

# 2. abrir o painel
http://localhost:5678

# 3. importar um workflow
# Menu → Workflows → Import from File → workflows/<nome>/workflow.json

# 4. configurar as credenciais no painel do n8n e ativar
```

**Variáveis de ambiente** (via `.env`, nunca commitadas):

```bash
N8N_USER= / N8N_PASSWORD=     # basic auth do painel
EVOLUTION_APIKEY=             # chave da instância Evolution API (WhatsApp)
GEMINI_API_KEY=              # Google AI Studio
```

---

## `$ cat seguranca.txt`

```
⚠  Os workflow.json foram exportados SEM credenciais e sanitizados:
   · chaves e tokens → referências a variáveis de ambiente ($env.*)
   · números de telefone → placeholders
   · caminhos pessoais → genéricos (/home/USER/...)

   Nenhum segredo, dado pessoal ou dado institucional neste repositório.
```

---

<div align="center">

```
// automação não é sobre economizar tempo.
// é sobre fazer mais do que você conseguiria sozinho.
```

**[⌂ Portfólio](https://bjr0drigues.github.io)** · **[GitHub](https://github.com/BJR0drigues)** · Planaltina-GO

</div>
