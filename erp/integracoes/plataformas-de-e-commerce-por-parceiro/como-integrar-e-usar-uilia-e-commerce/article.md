# Como integrar e usar UILIA E-commerce

A integração liga a loja UILIA E-commerce ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Ao mapear situações, não use um código já gravado.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Os campos abaixo não são obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração** e selecione UILIA E-commerce no grupo de plataformas de ecommerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
4. Na etapa de preços, escolha a regra de utilização de preços, como percentual em regras de preço.
5. Em **Integrações**, no card do canal já instalado, escolha **gerenciar**.
6. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. A tela pode exibir o aviso **Verificando autenticação**.

   ![Aba Conexão com o nome da integração e a situação conectada](screenshots/1.png)

7. Na aba **Produtos**, abra **Regras de Estoque**.
8. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
10. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque com atualização, depósitos e lançamento de saídas](screenshots/2.png)

11. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
12. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
13. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas, como 10,00, e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

14. Clique em **Adicionar regra de preço e pesos**.
15. Em **Regra de preço e peso**, escolha **Valor fixo** ou **Por faixa de peso**. Informe, se for o caso, o limite de preço máximo, o valor até, o peso **De** e **Até** e o valor do frete, com vírgula decimal, como até R$ 150,00, de 0,500 kg até 2,000 kg e frete R$ 15,00.

   ![Regra de preço e peso por faixa](screenshots/4.png)

16. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** como **Sim** ou **Apenas para novos produtos**.
17. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
18. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos com imagens, dias de preparação e SKU](screenshots/5.png)

19. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ligue ou desligue os interruptores que quiser usar:
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
20. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos com interruptores e regra de pagamento](screenshots/6.png)

21. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
22. Selecione a **Natureza de operação para venda** já cadastrada.
23. Se precisar de outra natureza, ligue **Natureza diferente para contribuintes do ICMS** e selecione a natureza no segundo campo.

   ![Dados fiscais com envio da NFe e natureza de operação](screenshots/7.png)

24. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
25. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos com valor fixo, taxa e base da comissão](screenshots/8.png)

26. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
27. Informe o **Código da situação no E-commerce** e selecione a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
28. Ligue **Permite retroceder situação** só se a situação puder voltar.

   ![Situações de pedidos mapeadas](screenshots/9.png)

29. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma da loja.
30. Selecione a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**.

   ![Formas de recebimento com meio Banco ou Gateway](screenshots/10.png)

31. Em **Formas de Frete**, informe a **Forma de envio** da loja, selecione a **Forma de frete** já cadastrada no ERP e informe o **Código na integração**.

   ![Formas de frete com forma de envio, forma de frete e código](screenshots/11.png)

32. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
33. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.

   ![Painel de categorias com a categoria selecionada](screenshots/15.png)

34. Clique em **Atribuir categoria**.
35. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do canal em **Integrações** oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.
