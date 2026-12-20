---
name: "analise-produtos-catalogo"
description: "Analise produtos e catálogo do Menu Integrado: cadastro, variações, fichas técnicas, métricas e histórico de vendas, incluindo atualizações solicitadas."
---

# Análise de produtos e catálogo

Use as tools MCP para consultar o catálogo e o desempenho dos produtos da unidade escolhida. Separe informações cadastrais, ficha técnica e histórico de vendas.

## Escopo e identificação

1. Identifique a unidade antes de consultar o catálogo.
2. Se a unidade não estiver clara, use `list_restaurants` e peça que o usuário escolha uma unidade antes de consultar o catálogo.
3. Use `list_menu_products` uma vez para localizar produtos e filtre o resultado em memória.
4. Se houver mais de um produto compatível, peça confirmação. Não escolha pelo primeiro resultado.
5. Depois de identificar o produto, use o `product_slug` retornado pelo catálogo.

## Escolha das tools

- Use `list_menu_products` para listar ou pesquisar produtos do catálogo.
- Use `list_menu_categories` somente quando precisar escolher uma categoria para atualizar um produto.
- Use `get_product_details` para informações cadastrais do produto.
- Use `get_product_variations` quando o usuário perguntar por variações e seus itens.
- Use `get_product_recipe` quando o usuário pedir a ficha técnica, insumos ou composição.
- Use `add_product_recipe_item` quando o usuário pedir para adicionar explicitamente um insumo à ficha técnica de um produto.
- Use `remove_product_recipe_item` quando o usuário pedir explicitamente para remover um insumo da ficha técnica de um produto.
- Use `update_product_recipe_item` quando o usuário pedir explicitamente para alterar a quantidade de um insumo já presente na ficha técnica.
- Use `create_input` quando o usuário pedir explicitamente para cadastrar um novo insumo.
- Use `update_input` quando o usuário pedir explicitamente para alterar o cadastro de um insumo existente.
- Use `get_products_metrics` para desempenho agregado de vários produtos em um período.
- Use `get_product_sales_history` para o histórico de um produto específico, agrupado por dia, semana, mês, trimestre ou ano.

Não chame detalhes, variações ou ficha técnica para todos os produtos quando o usuário pediu apenas uma listagem ou uma busca. Não faça uma chamada de histórico para cada produto quando uma métrica agregada resolver a pergunta.

## Atualização do produto

- Atualize o cadastro somente quando o usuário pedir explicitamente. Altere apenas os campos solicitados; não infira mudanças em preços ou disponibilidade.
- Identifique a unidade e o produto com `list_menu_products`; se houver mais de uma correspondência, peça ao usuário para escolher antes de alterar o cadastro. Se for mudar a categoria, consulte `list_menu_categories` e use um slug retornado para a mesma unidade.
- Se o usuário pedir uma imagem, gere-a com uma ferramenta disponível no cliente. Se não houver uma ferramenta, peça ao usuário que forneça a imagem; não diga que gerou uma imagem.
- Chame `update_product` com a unidade, o `product_slug` e somente os campos a alterar. Para mudar a categoria, consulte `list_menu_categories` e use o `category_slug` retornado para a mesma unidade. A tool também aceita canais de venda (`platform`, `marketplace`, `establishment`, `internal`), nome, descrição, preços, disponibilidade, informações dietéticas e imagem. Envie a imagem no formato aceito pela ferramenta, em PNG, JPEG ou WebP, com menos de 5 MB.
- A tool só aparece quando a conexão tem o escopo `mcp:write`. Se não estiver disponível, explique que é preciso autorizar novamente a conexão com permissão para atualizar produtos.
- Confirme a atualização somente depois de receber sucesso da tool.
- Use `add_product_recipe_item` somente quando o usuário pedir explicitamente para acrescentar um item. Identifique o produto com `list_menu_products`, informe o nome exato do insumo e a quantidade na unidade que o usuário indicou. A tool preserva os demais itens, converte entre unidades compatíveis de massa ou volume e não duplica um insumo já presente na ficha. Se ele já existir, informe a quantidade cadastrada e pergunte se o usuário quer alterá-la. Pergunte também pelos dados que faltarem; não invente ingredientes ou quantidades.
- Antes de `remove_product_recipe_item`, consulte a ficha com `get_product_recipe` e confirme que o insumo informado está presente. Use a tool somente diante de um pedido explícito; ela remove uma ocorrência do insumo e preserva os demais itens.
- Antes de `update_product_recipe_item`, consulte a ficha com `get_product_recipe` e confirme que o insumo informado está presente. Use a tool somente diante de um pedido explícito, informe a nova quantidade e a unidade indicada pelo usuário; a tool converte para a unidade cadastrada no insumo e preserva os demais itens.
- Antes de `create_input`, use `list_menu_categories` para selecionar a categoria da unidade. Pergunte se faltar o nome, a categoria ou a unidade de medida; não invente esses valores. Confirme o cadastro somente após a tool retornar sucesso.
- Para `update_input`, use o nome exato do insumo e altere somente os campos solicitados. Se o usuário pedir uma nova categoria, consulte `list_menu_categories` e use o slug retornado. Confirme a atualização somente após sucesso da tool.

## Análise e limites

- Para saber quanto um produto vendeu, quando vendeu ou como evoluiu, use `get_product_sales_history` com uma unidade, um produto e um período.
- Para comparar produtos, use `get_products_metrics` uma vez e compare os resultados retornados.
- Para comparar períodos de um produto, repita `get_product_sales_history` para cada período quando necessário.
- Combine detalhes, variações e ficha técnica somente quando a pergunta exigir uma análise do cadastro.
- Não afirme que códigos fiscais, descrições, macros ou custos estão corretos sem dados suficientes.
- Não invente ingredientes, valores nutricionais, margens ou informações que não estejam no retorno das tools.
- Diferencie quantidade de itens vendidos, quantidade de pedidos e faturamento.
- Informe a unidade, o produto e o período usados na resposta.
