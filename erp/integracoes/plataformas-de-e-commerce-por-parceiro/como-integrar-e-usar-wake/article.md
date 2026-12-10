# Como integrar e usar Wake

A integração da Wake com o ERP da Olist liga a loja ao ERP para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- A Wake precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalada com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias do mapeamento usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Depósito de empresa conectada sem envio de dados não entra no saldo enviado à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione a Wake no grupo de plataformas de e-commerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

4. Na etapa de preços, escolha a regra, como **Conforme regras de preço**, e informe o **Percentual** com vírgula e duas casas, por exemplo 10,00. A conexão e a regra de preço ficam prontas para a confirmação final do assistente.

   ![Etapa de preços da instalação](screenshots/14.png)

5. Em **Integrações**, no card da Wake já instalada, clique em **gerenciar**.
6. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

7. Na aba **Produtos**, abra **Regras de Estoque**. Nenhum campo desta tela é obrigatório.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque do conector](screenshots/2.png)

8. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. O campo não é obrigatório.
 - Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

9. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete, com valores em R$ e vírgula decimal.

   ![Regra de preço e peso por faixa](screenshots/4.png)

10. Em **Fluxo de Produtos**, ajuste o envio e a importação. Nenhum campo é obrigatório.
 - Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
 - Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
 - Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.

   ![Fluxo de produtos: imagens, preparação e SKU](screenshots/5.png)

11. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste os interruptores. Nenhum é obrigatório.
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
 - Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

12. Em **Dados Fiscais**, defina o envio da nota e a natureza. Os campos não são obrigatórios.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
 - Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
 - Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza nesse caso.

   ![Dados fiscais: NFe e natureza de operação](screenshots/7.png)

13. Em **Custos**, informe a comissão da integração. Os campos não são obrigatórios.
 - **Valor fixo (R$)**: valor em reais com vírgula decimal.
 - **Taxa (%)**: percentual com vírgula decimal.
 - **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração](screenshots/8.png)

14. Na aba **Mapeamentos**, abra **Situações de Pedidos** e relacione o **Código da situação no E-commerce** à **Situação no Sistema ERP**. Não use códigos já gravados. As situações disponíveis são **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** e **Em devolução**. Use **Permite retroceder situação** se a situação puder voltar. Os campos não são obrigatórios.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

15. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**. Os campos não são obrigatórios.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

16. Em **Formas de Frete**, informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**. Os campos não são obrigatórios.

   ![Mapeamento de formas de frete](screenshots/11.png)

17. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
18. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

19. Clique em **Atribuir categoria** para confirmar a categoria escolhida.
20. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card da Wake instalada passa a oferecer **gerenciar**, e a aba **Conexão** mostra a integração conectada.
