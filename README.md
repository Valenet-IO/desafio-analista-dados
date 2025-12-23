# Analista de Dados - Valenet

## Padaria Pão & Pão
A padaria **Pão & Pão** está passando por uma unificação dos seus sistemas.
Atualmente, os dados estão espalhados em quatro fontes distintas, cada uma representando um sistema diferente:
 1. [`menu.csv`](/dados/menu.csv) - Cardápio da padaria **Pão & Pão**.
 2. [`clientes.json`](/dados/clientes.json) - Lista de clientes da padaria **Pão & Pão**.
 3. [`Vendas.html`](/dados/Vendas.html) - Página com todas as vendas da padaria durante o primeiro trimestre de 2025.
 4. [`membros.json`](/dados/membros.json) - Assinaturas do programa de clientes premium da padaria, que concede benefícios aos assinantes e impacta regras de pontuação e métricas.

Para dar início a esse processo, você deve extrair os dados desses sistemas, organizar e desenvolver consultas de métricas e criar um painel do Power BI.

### Definição dos dados
 - A propriedade `cliente_id` nos dados de assinaturas corresponde ao `id` dos dados de clientes.
 - A coluna `produto` da página de vendas é o `item_id` presente no cardápio ([`menu.csv`](/dados/menu.csv)).
 - A coluna `cliente` da página de vendas é o `nome` do cliente.
 - O SGBD utilizado é de livre escolha, mas indicamos o uso do SQL Server. Para uma imagem Docker do SQL Server, veja o diretório ["recursos/sql-server"](./recursos/sql-server/) desse repositório.

### Python (ETL)
 1. Usando um HTTP request, extraia os dados contidos em [`clientes.json`](https://valenet-io.github.io/desafio-analista-dados/dados/clientes.json) para uma tabela SQL dedicada.
 2. Usando um HTTP request, extraia os dados contidos em [`membros.json`](https://valenet-io.github.io/desafio-analista-dados/dados/membros.json) para uma tabela SQL dedicada.
 3. Faça o download do arquivo [`menu.csv`](https://github.com/Valenet-IO/desafio-analista-dados/blob/main/dados/menu.csv) e depois extraia seus dados para uma tabela SQL dedicada.
 4. Usando web scraping, extraia os dados contidos em [`Vendas.html`](https://valenet-io.github.io/desafio-analista-dados/dados/Vendas.html) para uma tabela SQL dedicada.

#### Regras
 - Os dados de cada arquivo `.json` e `.csv` devem ser obtidos a partir de uma requisição HTTP.
 - Você deve fazer a extração dos dados de [`Vendas.html`](/dados/Vendas.html) usando técnicas de web scraping.
 - A extração dos dados deve levar em conta os melhores tipos de dado adequados do ponto de vista semântico e de precisão para cada informação.
 - Os dados entre as tabelas devem estar relacionados entre si quando aplicável, a partir de chaves estrangeiras.
 - Os dados devem ser tratados para evitar duplicatas.

#### Entrega
  - O(s) arquivo(s) `.py` utilizado(s)

### SQL (Métricas do trimestre)
Considere o trimestre presente nos dados disponíveis.

A partir dos dados coletados no item anterior, crie consultas SQL para responder a essas questões:
 1. Qual o total gasto por cada cliente da padaria?
 2. Quantos dias cada cliente realizou ao menos um pedido na padaria?
 3. Qual foi o primeiro pedido de cada cliente da padaria?
 4. Qual é o item mais pedido do cardápio? Quantas vezes esse item foi pedido?
 5. Qual é o item mais pedido por cada cliente?
 6. Qual foi o primeiro item que cada cliente pediu após se tornar um membro?
 7. Qual foi o último item pedido por cada cliente logo antes de se tornar membro?
 8. Qual é o total de itens pedidos por cada cliente antes de se tornar membro?
 9. Qual é o total gasto por cada cliente antes de se tornar membro?
 10. Dado que cada R$1,00 gasto vale 10 pontos e o "Pão de Queijo un." tem um multiplicador 2x, quantos pontos cada cliente teria?
 11. Dado que cada R$1,00 gasto vale 10 pontos e que na primeira semana após um cliente se tornar membro (período de 7 dias corridos, incluindo o dia de ingresso) ele ganhe um multiplicador 2x em todos os itens. Quantos pontos teriam os clientes Samuel e Daniel ao final de fevereiro?
 
#### Regras
 - Cada item deve estar em uma consulta diferente.

#### Entrega
  - Um arquivo `.sql` contendo a consulta usada para a extração da métrica por item.
  - O DDL das tabelas usadas nas consultas em um arquivo `.sql`.

### Power BI (Visualização unificada)
Com o banco de dados gerado nos passos anteriores, monte um dashboard que contenha essas informações:
 1. Total de pedidos (quantidade).
 2. Total de reais gasto por cada cliente.
 3. Total de novos membros.
 4. Melhor dia de venda.
 5. Um gráfico mostrando a distribuição dos itens pedidos.
 6. Resumo com todos os pedidos do mês selecionado, mostrados em uma tabela.

#### Regras
 - Os dados devem estar agrupados por mês com base na data da venda.
 - O mês do agrupamento deve poder ser escolhido pelo usuário.

#### Entrega
  - O arquivo `.pbix` gerado.


### Resultado final
Todos os arquivos descritos na seção "Entrega" de cada etapa devem estar disponíveis em um único repositório público do GitHub. O link do repositório deve ser enviado como resposta ao item da sua candidatura na Gupy.

Obrigado por participar do processo seletivo.
Desejamos sucesso na sua jornada!