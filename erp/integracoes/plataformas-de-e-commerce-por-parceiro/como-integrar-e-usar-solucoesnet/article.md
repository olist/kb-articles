# Como integrar e usar SoluçõesNet

A integração com a SoluçõesNet liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Em **Início > Integrações**, você instala o canal e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Os campos da configuração não são obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione **SoluçõesNet** no grupo de plataformas de e-commerce.
3. Clique em **instalar**.
4. Na etapa **Conexão**, preencha o acesso da loja.

   ![Etapa Conexão da instalação](screenshots/13.png)

5. Na etapa de preços, escolha a **Regra de utilização de preços**.

   ![Etapa de preços da instalação](screenshots/14.png)

6. Em **Início > Integrações**, no card da SoluçõesNet, clique em **gerenciar**.
7. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome e situação](screenshots/1.png)

8. Abra **Produtos** e, em **Regras de Estoque**, defina **Atualizar estoque na loja virtual a partir do ERP**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
10. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque do conector](screenshots/2.png)

11. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
12. Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
13. Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas, como 10,00, e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

   ![Regras de utilização de preços](screenshots/3.png)

14. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Informe, se quiser, o limite de preço máximo, o valor até, o peso **De** e **Até** e o valor do frete, em R$ com vírgula.

   ![Regra de preço e peso por faixa](screenshots/4.png)

15. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** como **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos](screenshots/5.png)

18. Abra **Pedidos** e, em **Fluxo de Pedidos**, ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

20. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
21. Selecione a **Natureza de operação para venda**.
22. Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza.

   ![Dados fiscais dos pedidos](screenshots/7.png)

23. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
24. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração](screenshots/8.png)

25. Abra **Mapeamentos** e, em **Situações de Pedidos**, informe o **Código da situação no E-commerce** e a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
26. Use **Permite retroceder situação** só quando a situação puder voltar. Não reutilize códigos já gravados.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

27. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma da loja.
28. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

29. Em **Formas de Frete**, informe a **Forma de envio**, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

30. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
31. No painel **Categorias**, use **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.

   ![Painel de categorias da loja](screenshots/15.png)

32. Clique em **Atribuir categoria**.
33. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card da SoluçõesNet em **Integrações** oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
