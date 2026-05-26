# Workflow: Bom Dia Inteligente

## O que faz

Todo dia às 07:00 dispara automaticamente, busca o clima atual da cidade, gera uma mensagem personalizada com Gemini AI e envia via WhatsApp.

## Fluxo detalhado

```
[Cron — 07:00 diário]
        ↓
[HTTP Request — Open-Meteo API]
  lat/lon de Planaltina-GO
  retorna: temperatura, condição climática, precipitação
        ↓
[Gemini AI — generate message]
  prompt com: data, temperatura, condição climática
  instrução: gerar mensagem de bom dia, tom leve, 2-3 linhas
        ↓
[WhatsApp — Evolution API]
  envia mensagem gerada para número configurado
```

## Credenciais necessárias

| Credencial | Onde configurar |
|------------|----------------|
| Google Gemini API Key | Google AI Studio → API Keys |
| Evolution API URL + Key | instância Evolution API local |

## Nós no n8n

- `Schedule Trigger` — cron `0 7 * * *`
- `HTTP Request` — GET Open-Meteo API (gratuito, sem auth)
- `Google Gemini Chat Model` — modelo `gemini-1.5-flash`
- `WhatsApp` — nó Evolution API ou HTTP Request
