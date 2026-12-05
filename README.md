# processo-de-vendas

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Desenhar e operar o processo comercial de infoproduto, educação, serviço ou software: etapas e critérios de passagem, qualificação, proposta e follow-up com prazo, objeção por tipo, o que medir por etapa e o handoff de marketing para vendas.

**Quando usar.** Use para "processo de vendas", "pipeline", "como eu vendo isso", "qualificar lead", "proposta comercial", "follow-up", "objeção", "fechamento", "conversão de vendas", "turma fechada", "venda corporativa", "call de vendas".

**Quando não usar.** NÃO use para a oferta (`offers`), copy (`copywriting`), prospecção fria (`cold-email`, `prospecting`), régua automatizada (`crm-lifecycle`), material de apoio ao vendedor (`sales-enablement`) nem roteamento de lead (`revops`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Reúna os estágios atuais do funil e os motivos de perda registrados.
2. Peça definição de estágios, régua de qualificação ou tratamento de objeções.
3. Combine por escrito com vendas o que é MQL, o SLA de resposta e o que vendas devolve.
4. Para revisar pipeline, trabalhe numa cópia: a skill recomenda, não edita o CRM.

## Exemplo

**Pedido ao agente:**

> Vendemos consultoria contábil para pequenas empresas no Brasil e o pipeline está cheio de propostas paradas. Organiza o processo.

**O que você recebe:**

Estágios com critério de entrada e saída observáveis.
Lista de oportunidades paradas com recomendação: retomar em data combinada, corrigir etapa ou encerrar com motivo.
Roteiro de objeções por tipo (preço, autoridade, tempo) e os cinco números semanais para acompanhar.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  higiene-de-oportunidades.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `publico.principal` | quem compra/usa, em uma frase |
| `publico.dores` | 3 a 5 dores |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `oferta.plataforma_pagamento` | ex.: Stripe, Hotmart, Kajabi, Shopify, Mercado Pago |
| `oferta.provas` | números e casos que podem ser citados, cada um com fonte |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `vendas.modo_por_produto` | ver `references/contexto-do-projeto.md` da skill |
| `vendas.quem_vende` | ver `references/contexto-do-projeto.md` da skill |
| `vendas.motivos_de_perda` | ver `references/contexto-do-projeto.md` da skill |
| `vendas.local_do_registro` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-processo-de-vendas
cd skill-processo-de-vendas
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `processo-de-vendas` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
