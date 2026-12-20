---
name: "analise-operacional"
description: "Analise métricas, canais, clientes, estoque, iFood, repasses e documentos fiscais de unidades do Menu Integrado, incluindo retenção de clientes, avaliações, comparações, alertas de estoque e investigação de quedas."
---

# Análise operacional

Use as tools MCP para consultar dados reais e combine os resultados apenas quando isso ajudar a responder à pergunta.

## Escopo da unidade

1. Identifique exatamente uma unidade antes de consultar qualquer métrica.
2. Se o usuário não informar a unidade, chame `list_restaurants` e pare para pedir que ele escolha.
3. Se o nome corresponder a mais de uma unidade, mostre as opções e peça confirmação. Não escolha por semelhança.
4. Nunca chame uma tool analítica sem o `restaurant_slug` da unidade escolhida.
5. Cada chamada analítica deve consultar uma única unidade. Para comparar unidades, repita a mesma tool com um slug por vez.
6. Consulte todas as unidades somente quando o usuário pedir isso explicitamente, fazendo chamadas separadas.

Não descubra a unidade chamando métricas em todas as unidades. Não trate a primeira unidade retornada como escolha do usuário.

## Escolha das tools

- Use `get_order_metrics` para um resumo do período sem agrupamento.
- Use `get_utm_metrics` para consultar pedidos, quantidade e valor total agrupados pelas tags UTM de origem, mídia, campanha, termo e conteúdo. A consulta inclui pedidos não cancelados que tenham `utm_source` preenchida.
- Use `get_order_metrics_grouped` para evolução por dia, semana, mês, trimestre ou ano, podendo também agrupar por dimensões disponíveis.
- Use `sales_by_channel` para comparar canais de venda.
- Use `order_status_summary` para o resumo atual dos pedidos por status.
- Use `get_stock_alerts` para identificar produtos e insumos sem estoque ou abaixo do estoque mínimo cadastrado. Não use esta tool para inferir consumo ou estimar uma data de reposição.
- Use `search_stock_items` para localizar produtos ou insumos pelo nome antes de importar movimentações. Se houver mais de um resultado compatível, pergunte qual item o usuário quis dizer.
- Use `import_stock_movements` somente quando o usuário pedir explicitamente para importar movimentações. Use o código e a unidade retornados por `search_stock_items`; não invente esses valores nem o sinal da quantidade. Quantidades positivas adicionam estoque; negativas retiram. As movimentações ficam registradas na data da importação.
- Use `get_customer_retention_metrics` para medir clientes únicos, novos e recorrentes em um período. Não use esta tool para listar clientes ou obter dados pessoais.
- Use `get_review_metrics` para consultar o volume e a média das avaliações, a distribuição das notas, a evolução e até 100 avaliações recentes com comentários. Os resultados não incluem dados de identificação do cliente; sintetize temas recorrentes sem atribuir falas a pessoas.
- Use `get_ifood_metrics` para movimentações financeiras conciliadas e pagamentos do iFood. Para pedidos e descontos do iFood, use também `get_order_metrics`.
- Use `get_repass_metrics` para eventos que impactam o repasse do iFood.
- Use `get_fiscal_metrics` para documentos fiscais e sua relação com pedidos.
- Use `get_products_metrics` quando a pergunta envolver o desempenho agregado dos produtos.

Consulte somente as tools necessárias. Para investigar uma queda, comece pela métrica geral e aprofunde em canais, produtos, avaliações, cancelamentos, iFood, repasses ou fiscal conforme a evidência disponível. Não chame todas as tools por padrão.

## Períodos e resposta

- Use `from` e `to` no formato `YYYY-MM-DD`.
- Para filtrar pedidos por horário local em cada dia do período, passe `from_time` e `to_time` no formato `HH:MM` para `get_order_metrics`; o horário final é exclusivo.
- Para comparar períodos, repita a mesma tool para cada período.
- Informe sempre a unidade e o período consultados.
- Preserve os valores retornados pelo servidor; não estime dados ausentes.
- Diferencie faturamento, quantidade de pedidos, quantidade de itens, cancelamentos, taxas e repasses.
- Apresente primeiro um resumo curto e depois os detalhes relevantes das tools utilizadas.
