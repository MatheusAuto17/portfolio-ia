# Agente de atendimento e vendas no WhatsApp

**Cliente:** e-commerce de jogos digitais · **Em produção desde:** novembro de 2026 · **Formato:** projeto + mentoria (a dona da loja aprende a operar e evoluir a IA)

## O problema
A loja perdeu o atendente que respondia o WhatsApp. Cliente sem resposta é venda perdida, principalmente à noite e no fim de semana.

## O que o agente faz
- Atende **24 horas**.
- Consulta em tempo real o catálogo de **mais de 2.000 jogos** pela API da loja: preço, console e tipo de conta.
- Leva o cliente até o link de compra e confirma o pagamento.
- **Passa para a atendente** quando o caso pede. Quando ela responde, a IA sai daquela conversa.
- Convida para o grupo VIP quem parou de responder.

## Arquitetura

```mermaid
flowchart LR
  C[Cliente no WhatsApp] --> E[Entrada<br/>junta mensagens em sequência]
  E --> M[(Memória por conversa<br/>Redis com prefixo por cliente)]
  M --> A[Agente de IA<br/>OpenAI]
  A -->|ferramenta| CAT[API do catálogo da loja]
  A --> V{Precisa de humano?}
  V -->|sim| H[Atendente]
  V -->|não| R[Resposta ao cliente]
  T[Rotina] -->|sem resposta| VIP[Convite ao grupo VIP]
```

## Decisões
| Decisão | Por quê |
|---|---|
| **Catálogo pela API da loja**, e não por planilha | O preço muda; a IA nunca responde preço sem consultar antes |
| **Modelo menor (GPT-4.1 mini)** | O maior custava caro demais para o volume; o menor deu conta com um prompt bem escrito |
| **Sem RAG por enquanto** | Medi as buscas: só uma falhava de verdade. RAG seria complexidade sem ganho |
| **Memória com prefixo por cliente** | Dois clientes no mesmo Redis, com a chave igual ao número de telefone, cruzaram memória. O prefixo resolveu |
| **A atendente assume e a IA se cala** | Evita duas respostas para o mesmo cliente |

## Números medidos (26 a 29/11/2026, versão atual)
- **90** clientes reais atendidos
- **36** receberam o link de compra
- **23** passados para a atendente: o próximo ajuste é reduzir esse número

## Imagens
<!-- Print do fluxo no n8n SEM o nome do workflow/loja e sem credenciais -->
