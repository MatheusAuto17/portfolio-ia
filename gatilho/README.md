# Gatilho: automação de Instagram e publicador multiplataforma

**Papel:** criador (projeto próprio) · **Desde:** novembro de 2026 · **Uso real:** um cliente de hotelaria

## O que faz
- **Comentário → DM:** a pessoa comenta uma palavra no post e recebe na hora uma mensagem com botão e material.
- **Publicador:** o vídeo sobe uma vez e vai para YouTube, TikTok (como rascunho) e Instagram, pelas APIs oficiais.
- **Painel:** várias contas, agenda, visualizações e alcance por post, leads e mensagens.

## Arquitetura

```mermaid
flowchart LR
  U[Navegador] -->|vídeo direto,<br/>link temporário| R2[(Cloudflare R2<br/>bucket privado)]
  U --> P[Painel web]
  P --> DB[(PostgreSQL<br/>tokens cifrados)]
  W[Worker Python<br/>Docker na VPS<br/>sem porta aberta] -->|pede trabalho<br/>assinado com HMAC| P
  R2 -->|link temporário| W
  W --> YT[YouTube API]
  W --> TT[TikTok API]
  P --> IG[API da Meta<br/>Instagram]
```

## Decisões de arquitetura
| Decisão | Por quê |
|---|---|
| **O worker não guarda nenhum segredo** (nem senha do banco, nem refresh token) | Se a VPS for invadida, as contas do YouTube e do TikTok continuam seguras. A cada vídeo, ele recebe só um acesso que vence em ~1 h |
| **Pedidos assinados com HMAC**, janela de 5 min, cada pedido vale uma vez | Ninguém consegue repetir ou forjar um pedido para o painel |
| **Permissões mínimas** (`youtube.upload`, `video.upload`, chave do R2 restrita a um bucket) | Cada chave só faz o necessário |
| **Mídia no R2, dados no PostgreSQL** | Um vídeo real de 128,7 MB falhou no limite de 50 MB por arquivo do plano usado. O R2 aceita arquivos grandes e não cobra saída |
| **Imagem Docker montada no GitHub Actions** | A VPS só baixa a imagem pronta, e nada é compilado no servidor |

## Como foi construído: dois agentes de IA
Um agente **constrói** e outro, de outro modelo e com outra conversa, **só tenta reprovar**. O revisor roda os testes sozinho e estraga o código de propósito para ver se os testes percebem.

| Etapa | Construção | Testes | Revisor |
|---|---|---|---|
| Contas e painel, volta 1 | 25 min | 122 | **Reprovou:** achou uma brecha de redirecionamento aberto |
| Contas e painel, volta 2 | ~3 min | 124 | Aprovou |
| Núcleo (envio, fila, comentário → DM) | 30 min | 234 | Aprovou: 11 de 11 defeitos plantados pegos |
| Troca do login da Meta + 6 ajustes | 21 min | 271 | Aprovou: **19 de 19** defeitos plantados pegos |

Commit e publicação passam sempre por revisão humana.

## Imagens
<!-- Prints sem URL do painel, tokens ou contas de clientes -->
