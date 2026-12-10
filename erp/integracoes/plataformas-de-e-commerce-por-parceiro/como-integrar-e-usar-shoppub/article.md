# Como integrar e usar Shoppub

A integração com a Shoppub liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros que já existem no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora do saldo enviado à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração** e selecione Shoppub no grupo de plataformas de e-commerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
4. No card da Shoppub, escolha **gerenciar**.
5. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação. Pode aparecer o aviso **Verificando autenticação**.

   ![Aba Conexão com nome da integração, situação e Salvar](screenshots/1.png)

6. Na aba **Produtos**, abra **Regras de Estoque**.
7. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
8. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
9. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque com atualização, depósitos e lançamento de saídas](screenshots/2.png)

10. Abra **Preços** e, em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
11. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
12. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

13. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Informe, quando usar, o limite de preço máximo, o valor até, o peso **De** e **Até** e o valor do frete, com valores em R$ e vírgula decimal.

   ![Regra de preço e peso por faixa](screenshots/4.png)

14. Abra **Fluxo de Produtos**.
15. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos com imagens, preparação e SKU](screenshots/5.png)

18. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

20. Abra **Dados Fiscais**.
21. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
22. Selecione a **Natureza de operação para venda**.
23. Ligue **Natureza diferente para contribuintes do ICMS** se a venda desse contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais da NFe e natureza de operação](screenshots/7.png)

24. Abra **Custos** e informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
25. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos da comissão](screenshots/8.png)

26. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
27. Informe o **Código da situação no E-commerce** enviado pela loja, sem repetir um código já gravado, e escolha a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
28. Ligue **Permite retroceder situação** só quando a situação puder voltar.

   ![Situações de pedidos](screenshots/9.png)

29. Abra **Formas de Recebimento**.
30. Ligue **Importar forma de recebimento nos pedidos** se os pedidos devem trazer a forma da loja.
31. Selecione a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.

   ![Formas de recebimento](screenshots/10.png)

32. Abra **Formas de Frete**.
33. Informe a **Forma de envio** da loja, selecione a **Forma de frete** já cadastrada no ERP e informe o **Código na integração**.

   ![Formas de frete](screenshots/11.png)

34. Abra **Categorias** e clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
35. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.
36. Clique em **Atribuir categoria**.

   ![Painel de categorias](screenshots/15.png)

37. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card da Shoppub em **Início > Integrações** oferece **gerenciar**. Na aba **Conexão**, você consulta o nome da integração e a situação da conexão.
