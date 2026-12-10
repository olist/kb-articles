# Como integrar e usar Oruc

A integração liga a loja Oruc ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- Cadastre no ERP as situações, formas de recebimento, formas de frete e categorias que vai relacionar, e tenha os códigos correspondentes da loja.

## Importante
- Com a reserva de estoque habilitada, evite o lançamento automático de estoque ao salvar a nota.
- Depósito de empresa conectada sem envio de dados não entra no saldo enviado à loja.
- Não reuse um código de situação já gravado.
- Os campos da configuração não estão marcados como obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione Oruc no grupo de plataformas de ecommerce.
4. Siga **instalar** e preencha o acesso da loja na etapa **Conexão**.
5. Com o canal instalado, no card escolha **gerenciar**.
6. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome da integração e situação](screenshots/1.png)

7. Na aba **Produtos**, abra **Regras de Estoque**.
8. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
10. Marque **Utilizar estoque de segurança** se quiser reservar esse estoque.

   ![Regras de estoque do conector](screenshots/2.png)

11. Abra **Preços**.
12. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
13. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
14. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

15. Clique em **Adicionar regra de preço e pesos**.
16. Defina **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso de/até e valor do frete, com valores em R$ e vírgula decimal.

   ![Regra de preço e peso](screenshots/4.png)

17. Abra **Fluxo de Produtos**.
18. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
19. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
20. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos](screenshots/5.png)

21. Na aba **Pedidos**, abra **Fluxo de Pedidos**.
22. Ajuste os interruptores **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
23. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

24. Abra **Dados Fiscais**.
25. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
26. Selecione **Natureza de operação para venda**.
27. Ligue **Natureza diferente para contribuintes do ICMS** se a venda ao contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais](screenshots/7.png)

28. Abra **Custos**.
29. Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
30. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração](screenshots/8.png)

31. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
32. Informe **Código da situação no E-commerce** e selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
33. Ajuste **Permite retroceder situação**.

   ![Situações de pedidos](screenshots/9.png)

34. Abra **Formas de Recebimento**.
35. Ajuste **Importar forma de recebimento nos pedidos**.
36. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Formas de recebimento](screenshots/10.png)

37. Abra **Formas de Frete**.
38. Relacione **Forma de envio**, **Forma de frete** e **Código na integração**.

   ![Formas de frete](screenshots/11.png)

39. Abra **Categorias**.
40. Clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
41. Em **Pesquise a categoria ou selecione abaixo**, busque ou selecione a categoria da loja.
42. Clique em **Atribuir categoria**.

   ![Painel de categorias](screenshots/15.png)

43. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
No card do canal, **gerenciar** abre a aba **Conexão**, onde você consulta o nome da integração e a situação da conexão.
