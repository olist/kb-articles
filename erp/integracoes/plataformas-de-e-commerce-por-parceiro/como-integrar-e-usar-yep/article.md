# Como integrar e usar Yep

A integração com o Yep liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Em **Início > Integrações**, instale o canal e ajuste o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Não reuse um código de situação já gravado.
- Os campos da configuração não são obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração**.
3. Selecione **Yep** no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. No card do canal, escolha **gerenciar**.
6. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

7. Na aba **Produtos**, abra **Regras de Estoque**.
8. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
10. Marque **Utilizar estoque de segurança** se quiser reservar saldo antes do envio à loja.

   ![Regras de estoque do conector](screenshots/2.png)

11. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
12. Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
13. Em **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas, como 10,00, e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

14. Clique em **Adicionar regra de preço e pesos** e defina **Valor fixo** ou **Por faixa de peso**, com limite de preço, valor até, peso de/até e valor do frete, se precisar.

   ![Regra de preço e peso por faixa](screenshots/4.png)

15. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** como **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** conforme o envio que deseja.

   ![Fluxo de produtos, imagens e SKU](screenshots/5.png)

18. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

20. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
21. Selecione **Natureza de operação para venda**.
22. Ligue **Natureza diferente para contribuintes do ICMS** e selecione a segunda natureza, se a venda exigir outra natureza.

   ![Dados fiscais e natureza de operação](screenshots/7.png)

23. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
24. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos e comissão da integração](screenshots/8.png)

25. Na aba **Mapeamentos**, abra **Situações de Pedidos**, informe **Código da situação no E-commerce** e selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
26. Ajuste **Permite retroceder situação**.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

27. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma da loja.
28. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

29. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** e **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

30. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
31. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

32. Clique em **atribuir categoria**.
33. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card do canal passa a oferecer **gerenciar**, e a aba **Conexão** mostra a integração conectada. Estoque, preços, pedidos e mapeamentos seguem o que você definiu nas abas.
