# Como integrar e usar Webstore

A integração da Webstore liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora dos saldos enviados à loja.

## Instruções
### Instalar a Webstore

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione a Webstore no grupo **plataformas de e-commerce**.
3. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

4. Na etapa de preços, escolha a regra de utilização, como percentual em regras de preço. A conexão e a regra ficam prontas para a confirmação final dessa etapa.

   ![Etapa de preços com regras de preço](screenshots/14.png)

### Gerenciar a integração

1. Acesse **Início > Integrações**.
2. No card da Webstore, clique em **gerenciar**.
3. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome e situação](screenshots/1.png)

4. Na aba **Produtos**, abra **Regras de Estoque**.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque](screenshots/2.png)

8. Em **Preços**, em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
9. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
10. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

11. Clique em **Adicionar regra de preço e pesos** se precisar de valor fixo ou faixa de peso. Em **Regra de preço e peso**, escolha **Valor fixo** ou **Por faixa de peso** e informe limite de preço, peso **De**/**Até** e valor do frete, com valores em R$ e vírgula decimal.

   ![Regra de preço e peso por faixa](screenshots/4.png)

12. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
13. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
14. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** conforme o envio que deseja.

   ![Fluxo de produtos](screenshots/5.png)

15. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste:
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
16. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

17. Em **Dados Fiscais**, em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
18. Selecione **Natureza de operação para venda**.
19. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais](screenshots/7.png)

20. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
21. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração](screenshots/8.png)

22. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
23. Informe **Código da situação no E-commerce** com um código da loja que ainda não esteja gravado.
24. Selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
25. Ajuste **Permite retroceder situação**.

   ![Situações de pedidos](screenshots/9.png)

26. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido.
27. Selecione **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.

   ![Formas de recebimento](screenshots/10.png)

28. Em **Formas de Frete**, informe **Forma de envio**, selecione **Forma de frete** e preencha **Código na integração**.

   ![Formas de frete](screenshots/11.png)

29. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
30. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.

   ![Painel de categorias](screenshots/15.png)

31. Clique em **Atribuir categoria**.
32. Clique em **Salvar**. A configuração do conector é gravada.

## Resultado
O card da Webstore em **Início > Integrações** oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.
