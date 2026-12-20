---
name: "marketing-anuncios"
description: "Crie cupons, promoções de fidelidade e campanhas de anúncios no Menu Integrado. Use quando o usuário pedir explicitamente para criar uma dessas ações."
---

# Marketing: cupons, promoções e anúncios

## Cupons

1. Identifique a unidade. Se não estiver clara, use `list_restaurants` e peça que o usuário escolha.
2. Para criar um cupom, obtenha o código e o tipo de desconto: valor fixo, percentual ou frete grátis. Pergunte pelos dados obrigatórios que faltarem; não invente códigos ou valores. Sem validade, o cupom não expira. Sem pedido mínimo informado, o pedido mínimo é zero.
3. `create_coupon` exige `mcp:write` e um plano com acesso a marketing. Confirme a criação e informe os parâmetros retornados.

## Promoções de fidelidade

1. Identifique a unidade. Se não estiver clara, use `list_restaurants` e peça que o usuário escolha.
2. Antes de criar a promoção, obtenha o nome, uma meta (quantidade de pedidos, valor acumulado ou ambas) e a recompensa (valor fixo, percentual ou frete grátis). Quando as duas metas forem informadas, ambas precisarão ser atingidas. Pergunte pelos dados que faltarem; não invente metas ou recompensas.
3. Informe a validade ou restrições somente quando o usuário as solicitar. Sem validade, a promoção não expira.
4. `create_promotion` exige `mcp:write` e um plano com acesso a marketing. Confirme a meta e a recompensa na resposta.

## Anúncios

`create_ad` salva a campanha e enfileira sua ativação no Meta Ads. Isso poderá gerar gastos conforme o orçamento diário.

1. Identifique a unidade. Se não estiver clara, use `list_restaurants` e peça que o usuário escolha.
2. Peça as informações que faltarem: nome da campanha, orçamento diário na moeda da conta Meta e, para cada anúncio, nome interno, texto, título, link de destino e imagem.
3. Não estime nem invente o orçamento diário. O usuário precisa informar o valor.
4. Gere ou obtenha uma imagem PNG ou JPEG para cada anúncio. Envie cada imagem no formato aceito pela ferramenta, com menos de 30 MB.
5. `create_ad` exige `mcp:write` e um plano com acesso a marketing.
6. Após sucesso, confirme que a campanha foi salva e sua ativação foi enfileirada. Informe que poderá gerar gastos conforme o orçamento diário. Não diga que já está ativa.
