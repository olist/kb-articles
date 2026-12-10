# Como integrar e usar wBuy

A integração da wBuy liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Você instala o canal e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Depósito de empresa conectada sem envio de dados não entra no saldo enviado à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione **wBuy** no grupo de plataformas de e-commerce.
4. Clique em **instalar** e preencha o acesso da loja na etapa **Conexão**.
5. Se a wBuy já estiver instalada, no card do canal clique em **gerenciar**.
6. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório.
7. Na aba **Produtos**, abra **Regras de Estoque**.
8. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. O campo não é obrigatório.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
10. Marque **Utilizar estoque de segurança** se quiser usar esse saldo. A opção não é obrigatória.
11. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
12. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
13. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais, por exemplo 10,00, e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
14. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete.
15. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** como **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** somente se quiser esses envios. Nenhum dos dois é obrigatório.
18. Na aba **Pedidos**, em **Fluxo de Pedidos**, ligue o que a loja deve fazer: **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
20. Em **Dados Fiscais**, defina o **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
21. Selecione a **Natureza de operação para venda** entre as naturezas já cadastradas.
22. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte usar outra natureza e selecione essa natureza.
23. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal, se houver comissão.
24. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.
25. Na aba **Mapeamentos**, em **Situações de Pedidos**, informe o **Código da situação no E-commerce** com o código da loja e não reutilize códigos já gravados.
26. Selecione a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
27. Ligue **Permite retroceder situação** só se a situação puder voltar.
28. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se os pedidos devem trazer a forma da loja.
29. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
30. Em **Formas de Frete**, informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.
31. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
32. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.
33. Clique em **Atribuir categoria**.
34. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card da wBuy em **Integrações** passa a oferecer **gerenciar**. Na aba **Conexão**, você confere o nome da integração e a situação da conexão.
