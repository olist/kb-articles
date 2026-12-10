# Como integrar e usar Novaoito

A integração do Novaoito liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O Novaoito precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado no card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Se a reserva de estoque está habilitada, não use **Automático ao salvar a nota fiscal** em **Lançamento de estoque para saídas**.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Em **Código da situação no E-commerce**, não use códigos já gravados.
- Os campos abaixo não são obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o Novaoito no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão**.
5. Preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

6. Na etapa de preços, escolha a **Regra de utilização de preços**, como **Conforme regras de preço**, e informe o **Percentual** com vírgula decimal.

   ![Etapa de preços com regras de preço](screenshots/14.png)

7. Se o canal já estiver instalado, no card do Novaoito clique em **gerenciar**.
8. Na aba **Conexão**, confira o nome da integração e a situação. Em **Nome da integração no ERP**, digite o nome que identifica a loja no ERP.

   ![Aba Conexão com nome e situação](screenshots/1.png)

9. Abra a aba **Produtos** e o submenu **Regras de Estoque**.
10. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
11. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
12. Marque **Utilizar estoque de segurança** se quiser reservar esse estoque no envio.

   ![Regras de estoque do conector](screenshots/2.png)

13. Abra **Preços**.
14. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
15. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
16. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula decimal e, em **Forma para aplicar os valores adicionais**, escolha **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

17. Clique em **Adicionar regra de preço e pesos**.
18. Em **Regra de preço e peso**, escolha **Valor fixo** ou **Por faixa de peso**. Informe limite de preço máximo, valor até, peso de/até e valor do frete em R$, com vírgula decimal, quando a regra usar esses valores.

   ![Regra de preço e peso por faixa](screenshots/4.png)

19. Abra **Fluxo de Produtos**.
20. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
21. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
22. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos, imagens e SKU](screenshots/5.png)

23. Abra a aba **Pedidos** e o submenu **Fluxo de Pedidos**.
24. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
25. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

26. Abra **Dados Fiscais**.
27. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
28. Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
29. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais e natureza de operação](screenshots/7.png)

30. Abra **Custos**.
31. Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
32. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos e comissão da integração](screenshots/8.png)

33. Abra a aba **Mapeamentos** e **Situações de Pedidos**.
34. Informe **Código da situação no E-commerce** e, em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
35. Ligue **Permite retroceder situação** só se a situação puder voltar.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

36. Abra **Formas de Recebimento**.
37. Ligue **Importar forma de recebimento nos pedidos** se os pedidos devem trazer a forma da loja.
38. Selecione a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

39. Abra **Formas de Frete**.
40. Informe **Forma de envio**, selecione a **Forma de frete** já cadastrada no ERP e informe o **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

41. Abra **Categorias**.
42. Clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
43. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.
44. Clique em **atribuir categoria**.

   ![Painel de categorias da loja](screenshots/15.png)

45. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do canal instalado oferece **gerenciar**. Na aba **Conexão**, a situação mostra a integração conectada.

## Informações adicionais
- **Conforme lista de preços** exibe o seletor de lista. **Conforme regras de preço** exibe percentual, forma de aplicação e **Adicionar regra de preço e pesos**.
- Ligar **Natureza diferente para contribuintes do ICMS** exibe um segundo seletor de natureza.
