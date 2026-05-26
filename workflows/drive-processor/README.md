# Workflow: Drive Processor

## O que faz

Recebe um webhook com o ID de um documento do Google Drive, lê o conteúdo, processa com Gemini AI (sumarização ou extração) e salva o resultado em novo documento no Drive.

## Fluxo detalhado

```
[Webhook — POST /drive-process]
  body: { fileId, operation: "summarize" | "extract" | "classify" }
        ↓
[Google Drive — Read File]
  lê conteúdo do documento pelo fileId
        ↓
[Switch — por operação]
  ├── summarize → prompt de sumarização
  ├── extract   → prompt de extração de dados
  └── classify  → prompt de classificação
        ↓
[Gemini AI — processa com prompt adequado]
        ↓
[Google Drive — Create File]
  salva resultado como novo .txt ou .docx no Drive
        ↓
[Respond to Webhook]
  retorna: { success: true, outputFileId }
```

## Credenciais necessárias

| Credencial | Onde configurar |
|------------|----------------|
| Google Drive OAuth2 | n8n → Credentials → Google Drive OAuth2 |
| Google Gemini API Key | Google AI Studio → API Keys |

## Nós no n8n

- `Webhook` — método POST
- `Google Drive` — operação Read File
- `Switch` — roteamento por tipo de operação
- `Google Gemini Chat Model` — modelo `gemini-1.5-flash`
- `Google Drive` — operação Create File
- `Respond to Webhook` — resposta JSON
