# ⭐ Excel → WhatsApp — *tool de agente de IA*

Ferramenta **reutilizável, chamada por um agente de IA** (via `Execute Workflow Trigger`).
Recebe uma planilha, filtra as linhas relevantes e devolve o resultado no WhatsApp —
adaptando o formato ao tamanho do dado.

## Fluxo

```
[Trigger: chamado pelo Agente de IA]
        ↓
[HTTP Request] baixa a planilha (.xlsx)
        ↓
[Extract from File] lê as linhas do Excel
        ↓
[Code] filtra as linhas e monta a tabela
        ↓
[IF] cabe como texto? (até 15 linhas)
   ├── sim → [HTTP Request] envia a tabela no WhatsApp como texto
   └── não → [Convert to File] gera .xlsx só com o filtrado
             → [HTTP Request] envia a planilha no WhatsApp como arquivo
        ↓
[Set] devolve a resposta ao agente
```

## Por que importa

Mostra o padrão **agent-as-tool**: um workflow n8n exposto como ferramenta que um agente
de IA aciona quando precisa. Combina Code nodes (JS), branching condicional, conversão de
arquivo e integração com WhatsApp — o tipo de automação que empresas realmente pagam para ter.

## Nós (9)

`Execute Workflow Trigger` · `HTTP Request` (download) · `Extract from File` ·
`Code` (filtro) · `IF` · `HTTP Request` (texto) · `Convert to File` ·
`HTTP Request` (arquivo) · `Set`

## Credenciais

| Credencial | Via |
|------------|-----|
| Evolution API (WhatsApp) | variável de ambiente `EVOLUTION_APIKEY` |
