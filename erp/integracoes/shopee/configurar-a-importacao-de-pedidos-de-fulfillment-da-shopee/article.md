# Configurar a importação de pedidos de Fulfillment da Shopee

Na aba **Fulfillment** da integração Shopee, você define se os pedidos de Fulfillment entram no ERP da Olist e como o estoque desses pedidos é lançado. Também fica definido o depósito usado nessa importação.

## Pré-requisitos
- A integração Shopee já precisa estar conectada.
- O recurso é exclusivo do programa Full.

## Importante
- Com importação automática ou manual, o depósito de Fulfillment é exigido para salvar.
- O depósito é criado quando a importação não está desligada.
- Na criação do depósito, **CNPJ destinatário do depósito de Fulfillment** é obrigatório. **CNPJ remetente do depósito de Fulfillment** é opcional.

## Instruções
1. Acesse **Início > Integrações**.
2. No card **Shopee**, clique em **gerenciar**.
3. Abra a aba **Fulfillment**.

   ![Aba Fulfillment com a importação de pedidos e o lançamento de saídas](screenshots/22.png)

4. Em **Importar pedidos do Fulfillment**, defina a importação. Na aba, o controle é uma caixa de seleção. As formas de importação são **Automaticamente**, **Manualmente** e **Não importar**.
5. Em **Lançamento de saídas do Fulfillment**, escolha uma opção:
 - **Usar configuração padrão da conta**
 - **Manual**
 - **Automático ao autorizar a nota fiscal**
 - **Automático ao salvar a nota fiscal**
 - **Automático ao salvar o pedido**
 - **Automático ao marcar pedido como enviado**
6. Se a importação estiver automática ou manual, informe o **CNPJ destinatário do depósito de Fulfillment**. Se quiser, informe o **CNPJ remetente do depósito de Fulfillment**.
7. Clique em **Salvar**. A regra de importação e de estoque do Fulfillment fica gravada na integração.

## Informações adicionais
- O lançamento recomendado é **Automático ao marcar pedido como enviado**.
- O depósito de Fulfillment usa o tipo **Exclusivo canal de venda**.
