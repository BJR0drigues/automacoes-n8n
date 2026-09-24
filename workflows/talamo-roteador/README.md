# Tálamo — Roteador de Notas — *IA que organiza sozinha*

A cada **30 minutos**, varre o inbox de um vault Obsidian; o **Gemini classifica cada nota**
e decide a pasta de destino; o workflow move o arquivo e atualiza o estado.

## Fluxo

```
[Schedule Trigger — a cada 30 min]
        ↓
[Read/List Files] lista os arquivos do inbox do vault
        ↓
[HTTP Request → Gemini] classifica a nota e decide a pasta destino
        ↓
[Code] move o arquivo para a pasta certa
        ↓
[Code] atualiza o estado (o que já foi roteado)
```

## Por que importa

IA usada como **classificador/roteador** dentro de um processo real: em vez de um chat,
o modelo toma uma decisão estrutural (onde cada nota pertence) e o workflow age sobre ela —
automação de PKM sem intervenção humana.

## Nós (5)

`Schedule Trigger` · `Read Binary File` (list) · `HTTP Request` (Gemini Router) ·
`Code` (move) · `Code` (update state)

## Credenciais

| Credencial | Via |
|------------|-----|
| Google Gemini API | variável de ambiente `GEMINI_API_KEY` |
