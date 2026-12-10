# Como integrar e usar Anyshop

A integração do Anyshop liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Os campos da configuração não são obrigatórios.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, o lançamento automático de estoque ao salvar a nota não é recomendado.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione **Anyshop** no grupo de plataformas de e-commerce.
3. Clique em **instalar** e avance até a etapa **Conexão**.
4. Preencha o acesso da loja.

   ![Etapa Conexão da instalação do Anyshop](screenshots/13.png)

5. No passo 02/02, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.

   ![Passo de preços da instalação do Anyshop](screenshots/14.png)

6. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
7. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
8. Confirme a etapa para concluir a instalação.
9. No card do Anyshop, clique em **gerenciar**.
10. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. Altere o nome se quiser.
11. Na aba **Produtos**, em **Regras de Estoque**, defina **Atualizar estoque na loja virtual a partir do ERP**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
12. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
13. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
14. Em **Preços**, escolha de novo a **Regra de utilização de preços** e preencha a lista, o percentual ou a forma de aplicação, conforme a opção.
15. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Na faixa, defina limite de preço máximo, valor até, peso de e até e o valor do frete.
16. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
17. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
18. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser essas opções.
19. Na aba **Pedidos**, em **Fluxo de Pedidos**, ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
20. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
21. Em **Dados Fiscais**, defina **Envio de dados da NFe**: **Automático ao autorizar nota fiscal** ou **Manual**.
22. Selecione a **Natureza de operação para venda**.
23. Ligue **Natureza diferente para contribuintes do ICMS** se a venda ao contribuinte usar outra natureza e selecione essa natureza.
24. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
25. Escolha a **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.
26. Na aba **Mapeamentos**, em **Situações de Pedidos**, informe o **Código da situação no E-commerce**. Use o código da loja e não reutilize um código já gravado.
27. Selecione a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
28. Ligue **Permite retroceder situação** se a situação puder voltar.
29. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido.
30. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
31. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** e **Código na integração**.
32. Em **Categorias**, clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
33. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.

   ![Painel Categorias com a categoria selecionada](screenshots/15.png)

34. Clique em **Atribuir categoria**.
35. Clique em **Salvar**. A configuração do conector fica gravada e a situação da conexão continua na aba **Conexão**.

## Resultado
O card do Anyshop em **Início > Integrações** oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
