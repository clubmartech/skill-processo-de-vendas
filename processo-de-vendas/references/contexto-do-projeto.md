# Contexto do projeto — campos usados por `processo-de-vendas`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.modelo` | B2C: quem decide e quem paga são a mesma pessoa; B2B: raramente | B2B | sim |
| `mercado.segmento`, `mercado.moeda` | exemplos, ticket e linguagem da proposta | clínica; SaaS; EUR | recomendado |
| `mercado.jurisdicao_privacidade` | base legal do contato do lead | GDPR | recomendado |
| `publico.principal`, `publico.dores` | quem decide, objeções prováveis | "gestora de clínica, 35-50 anos" | sim |
| `oferta.produtos`, `oferta.preco_e_modelo` | o que se vende e se a venda é self-service ou assistida; sem preço não há proposta a escrever | "plano anual, 600 EUR" | sim |
| `oferta.plataforma_pagamento` | onde o pagamento fecha a venda (etapa Fechado) e de onde vem o evento | Stripe, Kajabi, Hotmart | recomendado |
| `oferta.provas` | provas e garantia que respondem à objeção de confiança, cada uma com fonte | "case X, +30% em 6 meses (fonte)" | recomendado |
| `canais.crm`, `canais.ativos` | onde registrar etapas e de onde vem o lead | HubSpot; planilha | recomendado |
| `operacao.aprovacao`, `operacao.regras_do_projeto` | quem aprova proposta e o que exige pergunta antes | "gestor aprova desconto" | recomendado |
| `vendas.modo_por_produto` | para cada produto: self-service ou assistida (e se há venda corporativa/turma fechada) | "curso: self-service; turma fechada: assistida" | sim |
| `vendas.quem_vende` | quem opera a venda assistida e quanto tempo isso custa | "fundador, único operador" | recomendado |
| `vendas.motivos_de_perda` | lista fixa de motivos de perda | preço; tempo; "não sei se é para mim"; precisa de aprovação; depois; silêncio | recomendado |
| `vendas.local_do_registro` | onde ficam as etapas enquanto não há CRM | planilha `vendas/pipeline` | recomendado |

## Sem o campo

- Sem `oferta.preco_e_modelo`: **não escreva proposta**; peça preço, condição e garantia. Pode desenhar etapas e critérios.
- Sem `vendas.modo_por_produto`: pergunte se a venda é self-service ou assistida; compare o custo de uma call com a margem de uma venda antes de recomendar venda assistida.
- Sem `canais.crm`: etapas Lead → Qualificado existem só em planilha com as colunas da tabela de etapas do `SKILL.md`; quando houver CRM, o modelo de contato vem de `crm-lifecycle`.
- Sem `oferta.provas`: a objeção de confiança fica sem resposta honesta; **não fabrique case, número ou garantia**.
- Sem histórico de perda: a lista de motivos é de partida, a ajustar com os primeiros 20 registros.

## Como o projeto usa a skill (a preencher)

### O gatilho de compra observável

Defina um comportamento, não "interesse": usou a ferramenta X três vezes, pediu proposta, respondeu com pergunta de preço. Se o tráfego chega por conteúdo ou ferramentas gratuitas, parte de quem chega **não é público do produto** (veio por tarefa pontual): segmente por tipo de página antes de qualquer taxa de conversão. Registre também o que falta para o gatilho ser medido: nome do evento no analytics, para onde vai o contato capturado, ligação entre evento anônimo e pessoa, e a base legal da captura (`governanca-e-privacidade`).

### Quem decide

Por persona do projeto: tipo (comprador que decide e paga; usuário; influenciador; parceiro). **Influenciador e parceiro não são alvo da página de vendas**; a resposta à objeção deles é conteúdo. Em venda a empresa, quem decide e quem paga do lado do cliente precisa ser levantado na qualificação: se não está documentado, marque `[PENDENTE DE CONFIRMAÇÃO]`.

### Objeções e provas

Use a objeção principal e a resposta aprovada de cada persona para a tabela "Objeções — por tipo". Lacunas mudam o tratamento: sem case documentado, não há "prova do mesmo perfil"; sem modelo de cobrança definido, "parcelar antes de descontar" não se aplica; e **não fabrique urgência nem escassez artificiais** (regra de marca e de publicidade em muitos mercados).

### Onde registrar

Enquanto não há CRM: planilha em `vendas.local_do_registro`. Fato novo sobre oferta, preço ou canal vai para o contexto do projeto, com confirmação do responsável.

### Regra de guarda

Enviar proposta, e-mail ou mensagem a lead real, alterar preço publicado ou condição comercial: pergunta antes (`operacao.regras_do_projeto`).
