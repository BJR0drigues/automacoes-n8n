# Briefing Matinal — *cron + API + IA*

Todo dia às **06:00** monta um briefing com o clima real de Planaltina-GO e envia no WhatsApp.

## Fluxo

```
[Schedule Trigger — 06:00 diário]
        ↓
[HTTP Request] clima real via wttr.in (Planaltina, BR)
        ↓
[Code] monta o briefing (data, temperatura, condição, tom do dia)
        ↓
[Code] envia a mensagem no WhatsApp (Evolution API)
```

## Por que importa

Automação agendada ponta a ponta: consumir uma API pública, transformar o dado em
uma mensagem útil e entregá-la sozinha, todo dia, sem ninguém apertar botão.

## Nós (4)

`Schedule Trigger` · `HTTP Request` (wttr.in) · `Code` (briefing) · `Code` (envio WhatsApp)

## Credenciais

| Credencial | Via |
|------------|-----|
| Evolution API (WhatsApp) | variável de ambiente `EVOLUTION_APIKEY` |
