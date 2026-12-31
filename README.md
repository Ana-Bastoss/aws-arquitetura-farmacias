# Arquitetura AWS para uma rede de farmácias

**Estudo de caso da DIO · Simulação de uma operação de distribuição farmacêutica**

Como conectar uma distribuidora central às suas unidades e entender se a mudança para a nuvem compensa? O exercício propõe uma aplicação de gestão de estoque e considera, em separado, o acesso a dados para pesquisa.

## Proposta de arquitetura

| Necessidade | Componente considerado | Decisão a validar |
|---|---|---|
| Consultar pedidos e estoque nas unidades | AWS Amplify para hospedagem da interface web | Determinar o volume de acessos e a frequência de atualização da interface. |
| Processar solicitações da aplicação | Amazon EC2 para o serviço de aplicação | Estimar a carga média e os picos antes de escolher a capacidade. |
| Registrar produtos e movimentações | Amazon RDS para o banco relacional | Avaliar o volume de dados, a frequência de cópias de segurança e os requisitos de recuperação. |
| Obter dados externos para pesquisa | AWS Data Exchange, opcional | Verificar a utilidade, a licença e o custo de cada conjunto antes de assinar. |

O fluxo proposto começa na interface. Uma API na instância EC2 processa a solicitação e consulta o banco no RDS. A aplicação e o banco são serviços separados. A pesquisa com dados de terceiros fica fora do fluxo de compra e estoque.

## Como avaliar o custo

1. Usar o mesmo período e a mesma carga para comparar o ambiente atual e a proposta.
2. Estimar computação, banco, armazenamento, cópias, tráfego e operação. Apurar os custos de migração à parte.
3. Calcular o custo mensal por pedido nos cenários de carga típica e de pico. Simular a assinatura de dados como opção separada.
4. Documentar as premissas e revisar a decisão se os picos ou a retenção de dados mudarem.

A entrega é uma proposta de arquitetura. Ainda faltam medições de consumo, orçamento e implantação para verificar se há economia.

**Autoria** · Ana Beatriz Gonçalves Bastos · Exercício de introdução à nuvem com AWS.

## Cenário do exercício

A empresa fictícia Abstergo Industries reúne uma distribuidora central e unidades de manipulação. O objetivo inicial é estudar a centralização do estoque. A consulta a fontes externas para pesquisa representa uma necessidade adicional, com orçamento separado.

| Pergunta para a próxima etapa | Informação necessária |
|---|---|
| Quanto custa atender cada unidade? | Custo mensal por serviço e número de unidades ativas. |
| Como a central reage a um pico de pedidos? | Pedidos por minuto, tempo de resposta e volume movimentado. |
| O estoque pode ser recuperado após uma falha? | Procedimento de restauração e resultado de um teste com dados fictícios. |

**Referência de contexto** · [AWS para Ciências Biológicas](https://aws.amazon.com/pt/health/life-sciences/) · Estudo original de 1º de setembro de 2025.
