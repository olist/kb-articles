# Como importar pedidos da Shopee

A importação de pedidos da Shopee é configurada na integração já conectada no ERP da Olist. Com a sincronização automática, os pedidos do canal entram no ERP, e você define como frete, nome, endereço e valores são tratados nessa entrada.

Em **Fulfillment**, você também importa pedidos de fulfillment e os identifica com um marcador, depois de vincular um depósito exclusivo.

## Pré-requisitos
- A integração da Shopee precisa estar conectada. Se houver mais de um card, use o card da integração que você vai configurar.

## Importante
- Não há botão para importar agora, importar por planilha ou importar pedidos antigos. Os pedidos entram pela sincronização automática da integração.
- Nenhum campo desta tela é obrigatório.

## Instruções
### Pela sincronização automática

1. Acesse **Início > Integrações**.
2. No card da integração Shopee conectada, clique em **gerenciar**.
3. Abra a aba **Pedidos** e clique em **Fluxo de Pedidos**.
4. Habilite **Sincronização automática de pedidos** e ajuste, se quiser, as regras de frete, nome, endereço e valores.

   ![Fluxo de Pedidos com a sincronização automática e as regras dos pedidos importados](screenshots/2.png)

#### Frete, nome e endereço

- **Importar valor do frete nos pedidos**
- **Formatar nome dos contatos no recebimento dos pedidos**
- **Utiliza Interpretador de endereços não estruturados para tratar os endereços**
- **Completar endereço do cliente a partir do CEP na importação de pedidos**: escolha **Não**, **Apenas se bairro não está informado** ou **Sempre**. O ERP consulta o CEP nos Correios.

#### Valores do pedido

- **Importar moedas como desconto no pedido de venda**
- **Importar taxa de cartão de crédito como outras despesas**
- **Defina como processar valores diferentes entre nota fiscal e pagamento integrado**: escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como 'Não integrado'**.

5. Ainda em **Pedidos**, abra **Dados Fiscais**.
6. Em **Bairro alternativo para emissão da nota fiscal**, informe o bairro padrão usado quando a Shopee não envia o bairro.
7. Em **Natureza de operação para venda**, escolha a natureza dos pedidos importados, entre as naturezas já cadastradas na conta.
8. Se quiser outra natureza para contribuintes do ICMS, habilite **Definir natureza de operação diferente para destinatários contribuintes do ICMS** e selecione **Natureza de operação de venda para destinatários contribuintes do ICMS**.

   ![Dados Fiscais com bairro alternativo e natureza para contribuintes do ICMS](screenshots/4.png)

9. Clique em **Salvar**. A integração fica com as regras de recebimento dos pedidos da Shopee.

### Pelos pedidos de Fulfillment

Cadastre antes um depósito exclusivo para fulfillment no ERP. Só então selecione-o em **Depósito do Fulfillment**.

1. Acesse **Início > Integrações**.
2. No card da integração Shopee conectada, clique em **gerenciar**.
3. Abra a aba **Fulfillment** e clique em **Configurações do Fulfillment**.
4. Habilite **Importar pedidos do Fulfillment**. Os pedidos de fulfillment passam a ser importados e identificados com um marcador.

   ![Configurações do Fulfillment com Importar pedidos do Fulfillment](screenshots/1.png)

5. Em **Depósito do Fulfillment**, selecione o depósito exclusivo já cadastrado. Se ele ainda não existir, acesse o link **Criar depósito**, cadastre o depósito e depois selecione-o na lista.

   ![Depósito do Fulfillment e o link Criar depósito](screenshots/3.png)

6. Em **Lançamento de estoque para saídas de pedidos Fulfillment**, escolha uma opção:
 - **Usar configuração padrão da conta**
 - **Manual**
 - **Automático ao autorizar a nota fiscal**
 - **Automático ao salvar a nota fiscal**
 - **Automático ao salvar o pedido**
 - **Automático ao marcar pedido como enviado**
7. Se a reserva de estoque estiver habilitada, não use o lançamento automático ao salvar o pedido. Isso invalida a reserva.
8. Clique em **Salvar**. Os pedidos de fulfillment passam a ser importados, identificados com um marcador e vinculados ao depósito escolhido.

## Resultado
A integração recebe os pedidos da Shopee pela sincronização automática, com as regras de frete, nome, endereço, valores, bairro e natureza que você gravou. Com a importação de fulfillment habilitada, esses pedidos entram identificados com um marcador e ligados ao depósito exclusivo.

## Informações adicionais
### A tela usa o termo Fulfillment

A configuração fala em Fulfillment, não em Shopee Full.
