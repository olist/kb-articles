# Como integrar e usar Digital Manager Guru

A integração liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- A ajuda de lançamento de estoque informa que a reserva de estoque está habilitada e não recomenda o lançamento automático ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração** e selecione o canal no grupo de plataformas de e-commerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

4. Na etapa de preços, escolha a regra de utilização de preços.

   ![Etapa de preços da instalação](screenshots/14.png)

5. Em **Início > Integrações**, no card do canal, escolha **gerenciar**.
6. Na aba **Conexão**, confira o nome da integração e a situação. O campo **Nome da integração no ERP** não é obrigatório.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

7. Na aba **Produtos**, abra **Regras de Estoque** e ajuste o envio de saldo e o lançamento das saídas. Estes campos não são obrigatórios:
 - **Atualizar estoque na loja virtual a partir do ERP**: Não atualizar, Enviar saldo físico ou Enviar saldo disponível
 - **Lançamento de estoque para saídas**: Usar configuração padrão da conta, Manual, Automático ao autorizar a nota fiscal, Automático ao salvar a nota fiscal, Automático ao salvar o pedido ou Automático ao marcar pedido como enviado
 - **Utilizar estoque de segurança**: marque a caixa se quiser usar estoque de segurança

   ![Regras de estoque do conector](screenshots/2.png)

8. Em **Preços**, escolha a **Regra de utilização de preços**. O campo não é obrigatório. As opções são **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
 - Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe **Percentual** com vírgula decimal e duas casas, como 10,00, e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

9. Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso De/Até e valor do frete. Use R$ nos valores em reais.

   ![Regra de preço e peso por faixa](screenshots/4.png)

10. Em **Fluxo de Produtos**, ajuste imagens, preparação e SKU. Estes campos não são obrigatórios:
 - **Enviar imagens dos produtos ao sincronizar**: Sim ou Apenas para novos produtos
 - **Ao importar produtos**: Importar imagens como anexos ou Apenas importar a URL externa das imagens
 - **Enviar dias para preparação ao sincronizar**: marque a caixa para enviar
 - **Na importação, atualizar Código (SKU)**: marque a caixa para atualizar o código

   ![Fluxo de produtos](screenshots/5.png)

11. Na aba **Pedidos**, abra **Fluxo de Pedidos**. Estes campos não são obrigatórios:
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
 - **Valores diferentes entre nota e pagamento**: Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado) ou Considerar pagamento como Não integrado

   ![Fluxo de pedidos](screenshots/6.png)

12. Em **Dados Fiscais**, defina o envio da nota e a natureza. Estes campos não são obrigatórios:
 - **Envio de dados da NFe**: Automático ao autorizar nota fiscal ou Manual
 - **Natureza de operação para venda**: selecione uma natureza já cadastrada
 - **Natureza diferente para contribuintes do ICMS**: ao ligar, selecione a outra natureza

   ![Dados fiscais dos pedidos](screenshots/7.png)

13. Em **Custos**, informe a comissão da integração. Estes campos não são obrigatórios:
 - **Valor fixo (R$)**: valor em reais com vírgula decimal
 - **Taxa (%)**: percentual com vírgula decimal
 - **Base de cálculo da comissão**: Total da venda ou Total da venda sem frete

   ![Custos da integração](screenshots/8.png)

14. Na aba **Mapeamentos**, abra **Situações de Pedidos** e relacione o código da loja à situação do ERP. Estes campos não são obrigatórios:
 - **Código da situação no E-commerce**: use o código informado pela loja e não repita códigos já gravados
 - **Situação no Sistema ERP**: Selecione, Em aberto, Faturado, Cancelado, Aprovado, Preparando envio, Enviado, Entregue, Pronto para envio, Dados incompletos, Não entregue ou Em devolução
 - **Permite retroceder situação**: ligue o interruptor se a situação puder voltar

   ![Mapeamento de situações de pedidos](screenshots/9.png)

15. Abra **Formas de Recebimento** e relacione o recebimento da loja. Estes campos não são obrigatórios:
 - **Importar forma de recebimento nos pedidos**
 - **Forma padrão**: forma de recebimento padrão dos pedidos
 - **Meio**: Banco ou Gateway
 - **Meio de recebimento**: conta ou gateway já cadastrado
 - **Categoria financeira padrão**

   ![Mapeamento de formas de recebimento](screenshots/10.png)

16. Abra **Formas de Frete** e relacione o frete da loja. Estes campos não são obrigatórios:
 - **Forma de envio**: nome da forma de envio da loja
 - **Forma de frete**: forma já cadastrada no ERP
 - **Código na integração**: código da forma de frete na loja

   ![Mapeamento de formas de frete](screenshots/11.png)

17. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
18. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja. O campo **Código da categoria no E-commerce** não é obrigatório e pode ser texto livre ou preenchido por esse seletor.

   ![Painel de categorias](screenshots/15.png)

19. Clique em **Atribuir categoria**.
20. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card do canal instalado oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.

## Informações adicionais
- Na aba **Conexão** pode aparecer o aviso **Verificando autenticação**.
