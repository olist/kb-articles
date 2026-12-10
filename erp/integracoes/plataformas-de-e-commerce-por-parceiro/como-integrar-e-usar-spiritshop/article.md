# Como integrar e usar Spiritshop

A integração com a Spiritshop liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione Spiritshop no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. Na etapa de preços, escolha a regra, como percentual em regras de preço.
6. Em **Integrações**, no card do canal, clique em **gerenciar**.
7. Na aba **Conexão**, confira o nome da integração e a situação. O campo **Nome da integração no ERP** é opcional. Pode aparecer o aviso **Verificando autenticação**.

   ![Aba Conexão com o nome da integração e a situação](screenshots/1.png)

8. Na aba **Produtos**, abra **Regras de Estoque**. Os campos são opcionais.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque do conector](screenshots/2.png)

9. Em **Preços**, defina **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
 - Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas, como 10,00, e **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

10. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso De/Até e valor do frete, por exemplo até R$ 150,00, de 0,500 kg até 2,000 kg, frete R$ 15,00.

   ![Regra de preço e peso por faixa](screenshots/4.png)

11. Em **Fluxo de Produtos**, ajuste o envio e a importação. Os campos são opcionais.
 - **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
 - **Ao importar produtos**: **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos, imagens e SKU](screenshots/5.png)

12. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste os interruptores, todos opcionais: **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
13. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

14. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**. Selecione **Natureza de operação para venda** entre as naturezas já cadastradas. Ao ligar **Natureza diferente para contribuintes do ICMS**, selecione a segunda natureza.

   ![Dados fiscais e natureza de operação](screenshots/7.png)

15. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos e comissão da integração](screenshots/8.png)

16. Na aba **Mapeamentos**, abra **Situações de Pedidos**. Informe **Código da situação no E-commerce** com o código da loja, sem repetir códigos já gravados. Em **Situação no Sistema ERP**, selecione a situação correspondente. **Permite retroceder situação** é opcional.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

17. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer o meio do pedido. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

18. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** já cadastrada no ERP e **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

19. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
20. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja. Você também pode preencher **Código da categoria no E-commerce**.

   ![Painel de categorias da loja](screenshots/15.png)

21. Clique em **Atribuir categoria**.
22. Clique em **Salvar**. A configuração do conector fica gravada e você consulta a situação em **Conexão**.

## Resultado
O card da Spiritshop em **Integrações** passa a oferecer **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
