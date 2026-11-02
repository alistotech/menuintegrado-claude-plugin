---
name: marketing-anuncios
description: Crie cupons e campanhas de anúncios no Menu Integrado. Use quando o usuário pedir explicitamente para criar um cupom ou anúncio.
---

# Marketing: cupons e anúncios

## Cupons

1. Identifique a unidade. Se não estiver clara, use `list_restaurants` e peça que o usuário escolha.
2. Para criar um cupom, obtenha o código e o tipo de desconto: valor fixo, percentual ou frete grátis. Pergunte pelos dados obrigatórios que faltarem; não invente códigos ou valores. Sem validade, o cupom não expira. Sem pedido mínimo informado, o pedido mínimo é zero.
3. `create_coupon` exige `mcp:write` e um plano com acesso a marketing. Confirme a criação e informe os parâmetros retornados.

## Anúncios

`create_ad` salva a campanha e enfileira sua ativação no Meta Ads. Isso poderá gerar gastos conforme o orçamento diário.

1. Identifique a unidade. Se não estiver clara, use `list_restaurants` e peça que o usuário escolha.
2. Peça as informações que faltarem: nome da campanha, orçamento diário na moeda da conta Meta e, para cada anúncio, nome interno, texto, título, link de destino e imagem.
3. Não estime nem invente o orçamento diário. O usuário precisa informar o valor.
4. Gere ou obtenha uma imagem PNG ou JPEG para cada anúncio. Envie cada imagem como data URL Base64, com menos de 30 MB.
5. `create_ad` exige `mcp:write` e um plano com acesso a marketing.
6. Após sucesso, confirme que a campanha foi salva e sua ativação foi enfileirada. Informe que poderá gerar gastos conforme o orçamento diário. Não diga que já está ativa.
