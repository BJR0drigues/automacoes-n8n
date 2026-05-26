# Workflow: Vault Analyzer

## O que faz

Todo domingo às 20:00 lê a estrutura do Obsidian vault, identifica problemas (notas sem links, MOCs desatualizados, arquivos órfãos) com análise de Gemini AI e envia relatório via WhatsApp.

## Fluxo detalhado

```
[Cron — domingo 20:00]
        ↓
[Execute Command — find + ls]
  lê estrutura de ~/Documentos/Nextvault
  lista arquivos .md, datas de modificação
        ↓
[Code Node — análise estrutural]
  identifica: notas sem backlinks, arquivos > 30 dias sem edição
  conta: total de notas, notas por pasta, MOCs
        ↓
[Gemini AI — análise e recomendações]
  prompt com estrutura do vault
  instrução: identificar gaps, sugerir conexões, priorizar revisões
        ↓
[WhatsApp — Evolution API]
  envia relatório formatado
```

## Credenciais necessárias

| Credencial | Onde configurar |
|------------|----------------|
| Google Gemini API Key | Google AI Studio → API Keys |
| Evolution API URL + Key | instância Evolution API local |

## Nós no n8n

- `Schedule Trigger` — cron `0 20 * * 0`
- `Execute Command` — leitura do sistema de arquivos (volume montado)
- `Code` — JavaScript para análise estrutural
- `Google Gemini Chat Model` — modelo `gemini-1.5-pro`
- `WhatsApp` — nó Evolution API ou HTTP Request
