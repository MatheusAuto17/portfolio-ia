# Ceroy: SaaS para agências de tráfego pago

**Papel:** cofundador, responsável por toda a tecnologia · **Desde:** setembro de 2026 · **No ar:** [ceroy.com.br](https://ceroy.com.br)

## O problema
O gestor de tráfego acompanha dezenas de contas de anúncio, clientes e leads em ferramentas espalhadas. Ele descobre tarde que um cliente gastou sem gerar resultado, e o relatório sai na mão.

A Ceroy nasceu de um painel de uso interno da agência do meu sócio e virou um produto para várias agências.

## O que a plataforma faz
- **Carteiras e termômetro do cliente:** investimento em Meta Ads por cliente e saúde de cada um (bom, atenção, crítico).
- **Análise diária e alertas** das contas.
- **CRM de leads** com etapas, responsável, tarefas e automações.
- **Formulários de captação** ligados ao CRM.
- **Servidor MCP:** o Claude e o ChatGPT consultam os dados da agência **só para leitura**.
- **Assinatura** com checkout próprio e programa de afiliados.

## Arquitetura

```mermaid
flowchart LR
  G[Gestor / agência] --> APP[App web<br/>TypeScript]
  IA[Claude / ChatGPT] -->|MCP + OAuth<br/>só leitura| MCP[Servidor MCP]
  APP --> API[Rotas de API<br/>confere organização e permissão]
  MCP --> API
  API --> DB[(PostgreSQL<br/>RLS por agência)]
  API --> COFRE[(Cofre de tokens<br/>AES-256-GCM)]
  API --> META[APIs oficiais da Meta]
  CRON[Rotinas agendadas] --> API
```

## Decisões de arquitetura
| Decisão | Por quê |
|---|---|
| **Isolamento por agência no próprio banco (RLS)** | Mesmo que o código erre, o banco recusa mostrar dado de uma agência para outra |
| **Login com 2FA**, exigido também pelo banco | Conta de agência dá acesso a contas de anúncio de clientes |
| **Tokens da Meta cifrados (AES-256-GCM)**, chave fora do banco | Um vazamento do banco sozinho não expõe as contas |
| **MCP só leitura, sem cadastro dinâmico de clientes OAuth** | Uma auditoria mostrou o risco de um conector falso pedir acesso; só clientes OAuth conhecidos entram |
| **Permissões por papel**: o dono decide o que o gestor vê | Financeiro e tempo da equipe ficam bloqueados por padrão |

## Próximo passo: a camada de IA
Hoje a Ceroy não tem IA conversacional ligada, por decisão. O plano, que vou documentar com números reais:
- agente de suporte com RAG sobre o manual;
- agente de vendas no WhatsApp;
- roteamento de modelos por tarefa;
- painel de custo por token.

## Imagens
<!-- Coloque aqui prints SEM dados de clientes (use contas de demonstração) -->
