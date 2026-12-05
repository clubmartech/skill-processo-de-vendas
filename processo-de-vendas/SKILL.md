---
name: processo-de-vendas
description: >-
  Desenhar e operar o processo comercial de infoproduto, educação, serviço ou software: etapas e critérios
  de passagem, qualificação, proposta e follow-up com prazo, objeção por tipo, o que medir por
  etapa e o handoff de marketing para vendas. Use para "processo de vendas", "pipeline", "como eu
  vendo isso", "qualificar lead", "proposta comercial", "follow-up", "objeção", "fechamento",
  "conversão de vendas", "turma fechada", "venda corporativa", "call de vendas". NÃO use para a
  oferta (`offers`), copy (`copywriting`), prospecção fria (`cold-email`, `prospecting`), régua
  automatizada (`crm-lifecycle`), material de apoio ao vendedor (`sales-enablement`) nem
  roteamento de lead (`revops`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `mercado.modelo`, `mercado.segmento`, `mercado.moeda`, `mercado.jurisdicao_privacidade`, `publico.principal`, `publico.dores`, `oferta.produtos`, `oferta.preco_e_modelo`, `oferta.plataforma_pagamento`, `oferta.provas`, `canais.crm`, `canais.ativos`, `operacao.aprovacao`, `operacao.regras_do_projeto`, `vendas.modo_por_produto`, `vendas.quem_vende`, `vendas.motivos_de_perda`, `vendas.local_do_registro`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Processo de vendas — do lead à decisão, com critério em cada etapa

A maioria das operações digitais tem tráfego, conteúdo e produto e não tem **processo comercial escrito**: a venda acontece quando o comprador se esforça sozinho. Esta skill existe para tornar a venda um processo com etapas, critérios e números — não um evento.

Ela cobre dois modos que se parecem e não são iguais: **venda self-service** (a pessoa compra sozinha numa página; o "vendedor" é a sequência de contatos) e **venda assistida** (call, proposta, negociação — turma fechada, corporativo, consultoria).

## Antes de desenhar: as três perguntas

1. **Quem decide e quem paga?** Em B2C são a mesma pessoa; em corporativo, raramente. O processo é desenhado para quem decide.
2. **Qual é o gatilho de compra observável?** Não "interesse" — um comportamento: usou a ferramenta X três vezes, pediu proposta, respondeu a um e-mail com pergunta de preço.
3. **Qual é o custo de uma venda assistida?** Se uma call custa mais do que a margem de uma venda, o produto é self-service, e o processo é a sequência de contatos, não a agenda de alguém.

## As etapas — e o critério de passagem de cada uma

| Etapa | Entra quando… | Sai quando… | Métrica |
| --- | --- | --- | --- |
| **Lead** | deixou contato com base legal (ou aviso/opt-out) válida na jurisdição | mostrou o gatilho de compra | leads/semana por origem |
| **Qualificado** | tem o problema, o poder e o momento (as três, não uma) | recebeu proposta ou link de compra | % lead → qualificado |
| **Proposta** | recebeu preço, prazo e condição por escrito | respondeu (sim, não, objeção) | dias até resposta |
| **Negociação** | levantou objeção ou pediu condição | aceitou ou recusou com motivo registrado | % proposta → fechado |
| **Fechado** | pagou (por qualquer meio do mercado: cartão, transferência instantânea, boleto, débito direto) | — | ticket médio, ciclo em dias |
| **Perdido** | recusou ou silenciou após o follow-up completo | motivo registrado (um de uma lista fixa) | % por motivo |

**Critério de passagem é regra, não sensação.** "Está quente" não é etapa. Se dois vendedores classificariam o mesmo lead de forma diferente, o critério está mal escrito.

## Qualificação — as três condições

| Condição | Pergunta que responde | Se falta |
| --- | --- | --- |
| **Problema** | ele nomeia o problema que quer resolver e o custo de não resolver? | nutrir com conteúdo; não vender |
| **Poder** | ele decide ou precisa convencer alguém? | pedir para incluir quem decide |
| **Momento** | há prazo ou evento que force a decisão? | agendar retomada com data, não "fica de olho" |

Um lead com duas de três não é "quase qualificado" — é lead. Vender para quem não tem poder ou momento gera proposta parada e pipeline inflado.

## Proposta e follow-up

- **Proposta cabe em uma página**: o problema nas palavras dele, o que ele recebe, preço e condição, prazo de validade, o próximo passo. O restante é anexo.
- **Follow-up tem número e prazo fixos**: defina antes (ex.: 4 contatos em 14 dias, canais alternados). Sem resposta ao fim, vai para Perdido com motivo "silêncio" — não fica eternamente em Proposta.
- **Cada follow-up traz algo**: um dado, um caso, uma resposta a objeção provável. "Só passando para saber" é custo sem valor.

## Objeções — por tipo, não por frase

| Tipo | Como soa | O que fazer |
| --- | --- | --- |
| **Preço** | "está caro" | voltar ao custo do problema não resolvido; parcelar antes de descontar |
| **Tempo** | "não tenho tempo agora" | mostrar o caminho mínimo (o que dá para fazer em 30 min por dia) |
| **Confiança** | "não sei se funciona para o meu caso" | prova específica do mesmo perfil; garantia |
| **Autoridade** | "preciso falar com…" | é falta de poder, não objeção: incluir quem decide |
| **Prioridade** | "vou deixar para depois" | é falta de momento: perguntar o que muda "depois" |

### Quando o cliente não objeta — só diz "legal" e silencia

Silêncio sem objeção não é objeção: é falta de informação. O erro é preencher o vazio
(apresentar mais, justificar preço, oferecer benefício que ninguém pediu) e criar uma objeção que
não existia. Faça o cliente falar:

1. **Devolva e espere:** "Quando você diz 'legal', o que exatamente fez sentido para você?" Depois, fique em silêncio.
2. **Régua de 0 a 10:** "De 0 a 10, quanto isso faz sentido para você hoje?"
3. **Pergunte para baixo, não para cima:** se ele responder 7, pergunte "por que 7 e não 4?", e não "por que não 10?". Assim ele lista os próprios motivos para comprar, em vez de defender os motivos para não comprar.
4. **Só então pergunte o que falta:** "o que faria virar 9?". A resposta é a objeção real; trate-a pela tabela acima. Use com cuidado: parte da literatura avisa que essa pergunta pode pôr a pessoa na defensiva. Se o tom esfriar, volte ao passo 3.

Origem: é a régua de prontidão da entrevista motivacional, usada em saúde
para fazer a pessoa verbalizar os motivos para mudar; quem verbaliza tem mais chance de agir
(materiais de universidades e centros de saúde pública que ensinam a técnica). Serve também em pesquisa de cancelamento e
entrevista com cliente (`pesquisa-com-cliente`).

**Quanto o vendedor fala:** o 43:57 (fala : escuta) dos melhores vendedores vem de um estudo antigo
da Gong com 25.537 ligações. A revisão de 2025, com 326 mil ligações, mostrou que o que diferencia
os melhores é manter a mesma proporção ganhando ou perdendo; a média geral é 60:40
([Gong](https://www.gong.io/blog/talk-to-listen-conversion-ratio)). Não cite 43:57 como regra atual.

Objeção repetida por mais de 20% dos leads é sinal de página ou oferta, não de vendedor — devolva para `offers` e `copywriting`.

## O handoff marketing → vendas

Escreva, por escrito e com os dois lados de acordo: **o que é MQL aqui** (o gatilho observável), **em quanto tempo vendas responde** (SLA), **o que vendas devolve** (motivo de perda, numa lista fixa). Sem isso, marketing culpa a qualidade da venda e vendas culpa a qualidade do lead — a definição está em `operacoes-marketing`.

## O que medir por semana

Cinco números, sempre os mesmos: leads por origem · % lead → qualificado · % proposta → fechado · ciclo médio em dias · motivos de perda (distribuição). Tudo o mais é derivado. Se algum não puder ser medido, é isso que se corrige primeiro (`exigencia-de-evidencia`).

## Procedimento complementar

Quando precisar auditar oportunidades paradas, próximo passo e previsão de fechamento, use a [ficha operacional](references/higiene-de-oportunidades.md). Carregue apenas neste caso; os princípios e as políticas existentes continuam nas suas fontes.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| como isso se aplica ao seu negócio: produtos, modo de venda, quem decide, motivos de perda, onde registrar | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Desenhar a oferta (promessa, prova, garantia, bônus) | `offers` |
| Escrever a página ou o e-mail de venda | `copywriting`, `emails` |
| Prospectar quem nunca ouviu falar | `prospecting`, `cold-email` |
| Régua automatizada e segmentação da base | [`crm-lifecycle`](../crm-lifecycle/SKILL.md) |
| Definir MQL, SLA e o processo documentado | [`operacoes-marketing`](../operacoes-marketing/SKILL.md) |
| A conta fechar (CAC, margem, comissão) | [`arquitetura-de-receita`](../arquitetura-de-receita/SKILL.md) |
| Medir cada etapa | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| Material de apoio ao vendedor | `sales-enablement` |
| Base legal do contato e do dado | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |

## Guard-rails

Desenhar processo, escrever proposta e responder objeção: livre. **Enviar** proposta, e-mail ou mensagem a lead real, alterar preço publicado ou condição comercial: pergunta antes — as regras de guarda do projeto vêm de `operacao.regras_do_projeto`. Dado de lead segue a skill de governança. Nunca prometer resultado que o produto não sustenta — é a marca que assina.
