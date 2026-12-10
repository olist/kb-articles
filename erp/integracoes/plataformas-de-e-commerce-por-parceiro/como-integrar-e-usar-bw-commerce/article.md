# Como integrar e usar BW Commerce

A integração do BW Commerce com o ERP da Olist liga a loja ao ERP para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**. Os campos dessa configuração não são obrigatórios.

## Pré-requisitos
- Tenha no ERP as situações, formas de recebimento, formas de frete e categorias que serão mapeadas, além dos códigos correspondentes da loja.

## Importante
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione **BW Commerce** entre as plataformas de e-commerce.
3. Clique em **instalar**.
4. Na etapa **Conexão**, preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

5. Na etapa de preços, em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
6. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Etapa de preços da instalação](screenshots/14.png)

7. Acesse **Início > Integrações** e, no card do BW Commerce, clique em **gerenciar**.
8. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome e situação](screenshots/1.png)

9. Abra **Produtos > Regras de Estoque**.
10. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.

   ![Regras de estoque do conector](screenshots/2.png)

11. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
12. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
13. Abra **Produtos > Preços** e escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.

   ![Regras de utilização de preços](screenshots/3.png)

14. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
15. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**.
16. Clique em **Adicionar regra de preço e pesos** e preencha **Valor fixo** ou **Por faixa de peso**, com limite de preço máximo, valor até, peso de/até e valor do frete, se precisar.

   ![Regra de preço e peso por faixa](screenshots/4.png)

17. Abra **Produtos > Fluxo de Produtos**.
18. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
19. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
20. Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
21. Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.

   ![Fluxo de produtos](screenshots/5.png)

22. Abra **Pedidos > Fluxo de Pedidos**.
23. Ajuste **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
24. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

25. Abra **Pedidos > Dados Fiscais**.
26. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
27. Selecione a **Natureza de operação para venda** já cadastrada.
28. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte precisar de outra natureza e selecione essa natureza.

   ![Dados fiscais do pedido](screenshots/7.png)

29. Abra **Pedidos > Custos**.
30. Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
31. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos e comissão](screenshots/8.png)

32. Abra **Mapeamentos > Situações de Pedidos** e clique em **adicionar mapeamento**.
33. Informe o **Código da situação no E-commerce** enviado pela loja, sem reutilizar um código já gravado, e selecione a **Situação no Sistema ERP**.
34. Ajuste **Permite retroceder situação** se essa situação puder voltar.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

35. Abra **Mapeamentos > Formas de Recebimento**.
36. Ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido.
37. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

38. Abra **Mapeamentos > Formas de Frete**.
39. Informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

40. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria.
41. No painel **Categorias**, use **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

42. Clique em **atribuir categoria**.
43. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do BW Commerce em **Integrações** passa a oferecer **gerenciar**. Na aba **Conexão**, você confere a situação da conexão.
