# Como integrar e usar JetEnterprise

A integração do JetEnterprise liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Em **Início > Integrações**, você instala o canal e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O JetEnterprise precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Na Conexão pode aparecer o aviso **Verificando autenticação**.

## Instruções
### Instalar o JetEnterprise

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione o JetEnterprise no grupo de plataformas de e-commerce.
3. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

4. Na etapa de preços, escolha a **Regra de utilização de preços**. Em **Conforme regras de preço**, informe o **Percentual** com vírgula decimal, como 10,00.

   ![Etapa de preços da instalação](screenshots/14.png)

5. Clique em **Salvar** para concluir a instalação. A conexão e a regra de preço ficam gravadas.

### Gerenciar o JetEnterprise

1. Acesse **Início > Integrações**.
2. No card do JetEnterprise, clique em **gerenciar**.
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação. O nome não é obrigatório.

   ![Aba Conexão com nome e situação](screenshots/1.png)

   ![Modal de regra de preço e peso por faixa, com limite de preço, antes de salvar.](screenshots/4.png)

4. Em **Produtos > Regras de Estoque**, ajuste o envio de saldo e o lançamento das saídas. Nenhum campo é obrigatório.
 - **Atualizar estoque na loja virtual a partir do ERP**: Não atualizar, Enviar saldo físico ou Enviar saldo disponível.
 - **Lançamento de estoque para saídas**: Usar configuração padrão da conta, Manual, Automático ao autorizar a nota fiscal, Automático ao salvar a nota fiscal, Automático ao salvar o pedido ou Automático ao marcar pedido como enviado.
 - **Utilizar estoque de segurança**: marque a caixa se quiser usar o estoque de segurança.

   ![Regras de estoque do conector](screenshots/2.png)

5. Em **Produtos > Preços**, escolha a **Regra de utilização de preços**: Preço fixo, Conforme lista de preços ou Conforme regras de preço.
 - Em Conforme lista de preços, selecione a **Lista de preços utilizada nos produtos**.
 - Em Conforme regras de preço, informe o **Percentual** com vírgula decimal e a **Forma para aplicar os valores adicionais**: Base simples ou Base por dentro.
 - Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso De/Até e valor do frete, com valores em R$ e vírgula decimal.

   ![Regras de utilização de preços](screenshots/3.png)

6. Em **Produtos > Fluxo de Produtos**, defina imagens, preparação e SKU. Nenhum campo é obrigatório.
 - **Enviar imagens dos produtos ao sincronizar**: Sim ou Apenas para novos produtos.
 - **Ao importar produtos**: Importar imagens como anexos ou Apenas importar a URL externa das imagens.
 - **Enviar dias para preparação ao sincronizar**: marque a caixa para enviar os dias.
 - **Na importação, atualizar Código (SKU)**: marque a caixa para atualizar o código.

   ![Fluxo de produtos](screenshots/5.png)

7. Em **Pedidos > Fluxo de Pedidos**, ligue ou desligue os interruptores. Nenhum é obrigatório: **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
 - Em **Valores diferentes entre nota e pagamento**, escolha Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado) ou Considerar pagamento como Não integrado.

   ![Fluxo de pedidos](screenshots/6.png)

8. Em **Pedidos > Dados Fiscais**, defina o envio da nota e a natureza. Nenhum campo é obrigatório.
 - **Envio de dados da NFe**: Automático ao autorizar nota fiscal ou Manual.
 - **Natureza de operação para venda**: selecione uma natureza já cadastrada.
 - Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza.

   ![Dados fiscais dos pedidos](screenshots/7.png)

9. Em **Pedidos > Custos**, informe a comissão. Nenhum campo é obrigatório.
 - **Valor fixo (R$)**: valor com vírgula decimal.
 - **Taxa (%)**: percentual com vírgula decimal.
 - **Base de cálculo da comissão**: Total da venda ou Total da venda sem frete.

   ![Custos e comissão](screenshots/8.png)

10. Em **Mapeamentos > Situações de Pedidos**, relacione o código da loja à situação do ERP. Não use códigos já gravados.
 - **Código da situação no E-commerce**: código informado pela loja.
 - **Situação no Sistema ERP**: Selecione, Em aberto, Faturado, Cancelado, Aprovado, Preparando envio, Enviado, Entregue, Pronto para envio, Dados incompletos, Não entregue ou Em devolução.
 - **Permite retroceder situação**: interruptor.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

11. Em **Mapeamentos > Formas de Recebimento**, relacione o recebimento da loja a um meio já cadastrado.
 - **Importar forma de recebimento nos pedidos**: interruptor.
 - **Forma padrão**: forma de recebimento padrão dos pedidos.
 - **Meio**: Banco ou Gateway.
 - **Meio de recebimento**: conta ou gateway já cadastrado.
 - **Categoria financeira padrão**: categoria já cadastrada.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

12. Em **Mapeamentos > Formas de Frete**, relacione o envio da loja à forma de frete do ERP.
 - **Forma de envio**: nome da forma de envio da loja.
 - **Forma de frete**: forma já cadastrada no ERP.
 - **Código na integração**: código da forma de frete na loja.

   ![Mapeamento de formas de frete](screenshots/11.png)

13. Em **Mapeamentos > Categorias**, informe o **Código da categoria no E-commerce** ou use o ícone de corrente, como na seção seguinte.
14. Clique em **Salvar**. A configuração do conector fica gravada e a aba **Conexão** mostra a integração conectada.

### Mapear categoria pelo seletor

1. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
2. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.

   ![Painel de categorias](screenshots/15.png)

3. Clique em **Atribuir categoria**. A categoria escolhida entra no mapeamento.

## Resultado
O card do JetEnterprise em **Início > Integrações** oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada, pronta para sincronizar estoque, preços, produtos e pedidos conforme as regras salvas.
