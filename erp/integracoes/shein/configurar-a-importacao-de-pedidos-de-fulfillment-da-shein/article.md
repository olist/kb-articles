# Configurar a importação de pedidos de Fulfillment da Shein

A importação de pedidos de Fulfillment da Shein traz esses pedidos para o ERP da Olist e os identifica com um marcador. Na integração da loja, você define se a importação fica ativa, qual depósito recebe esses pedidos e como o estoque das saídas é lançado.

## Importante
Se a reserva de estoque estiver habilitada, não use **Automático ao salvar o pedido** em **Lançamento de estoque para saídas de pedidos Fulfillment**. Esse lançamento invalida a reserva.

## Como acessar
Acesse **Início > Integrações**. No card da Shein, clique em **gerenciar** e abra a aba **Fulfillment**.

![Lista de integrações com o card Shein e o link gerenciar.](screenshots/2.png)

## Configurações do Fulfillment
O grupo **Configurações do Fulfillment** reúne a importação dos pedidos, o depósito e o lançamento de estoque das saídas.

- **Importar pedidos do Fulfillment**: ao habilitar, os pedidos de Fulfillment são importados e identificados com um marcador. A importação exige um depósito específico para fulfillment na configuração da integração.
- **Depósito do Fulfillment**: depósito usado nessa importação. A lista traz os depósitos já cadastrados na conta, como **E-commerce**, **Fulfillment** e **Amazon FBA Onsite**.
- **Lançamento de estoque para saídas de pedidos Fulfillment**: momento do lançamento das saídas desses pedidos. As opções são **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** e **Automático ao marcar pedido como enviado**.

![Configurações do Fulfillment com importação, depósito e lançamento de estoque.](screenshots/30.png)

1. Habilite **Importar pedidos do Fulfillment**.
2. Selecione o **Depósito do Fulfillment**.
3. Selecione o **Lançamento de estoque para saídas de pedidos Fulfillment**.
4. Clique em **Salvar**. As regras da integração são gravadas.
