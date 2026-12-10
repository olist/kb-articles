# Como integrar e usar Cartpanda

A integração liga a loja Cartpanda ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- No **Código da situação no E-commerce**, não use códigos já gravados.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Os campos da configuração não são obrigatórios.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione Cartpanda no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. Na etapa de preços, escolha a regra de utilização, como **Conforme regras de preço**, e informe o **Percentual** com vírgula e duas casas, por exemplo 10,00.

### Configurar o conector

1. Acesse **Início > Integrações**.
2. No card do canal, clique em **gerenciar**.
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com o nome da integração e a situação](screenshots/1.png)

4. Abra a aba **Produtos** e o submenu **Regras de Estoque**.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque do conector](screenshots/2.png)

8. Abra **Preços**.
9. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
10. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
11. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
12. Clique em **Adicionar regra de preço e pesos**.
13. Defina **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso **De** e **Até** e o valor do frete. Exemplo: por faixa de peso, até R$ 150,00, de 0,500 kg até 2,000 kg, frete R$ 15,00.

   ![Regra de preço e peso por faixa](screenshots/4.png)

14. Abra **Fluxo de Produtos**.
15. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

   ![Fluxo de produtos: imagens, preparação e SKU](screenshots/5.png)

18. Abra a aba **Pedidos** e o submenu **Fluxo de Pedidos**.
19. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
20. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos](screenshots/6.png)

21. Abra **Dados Fiscais**.
22. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
23. Selecione a **Natureza de operação para venda** já cadastrada.
24. Ligue **Natureza diferente para contribuintes do ICMS** se a venda ao contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais: NFe e natureza de operação](screenshots/7.png)

25. Abra **Custos**.
26. Informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
27. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos da integração](screenshots/8.png)

28. Abra a aba **Mapeamentos** e **Situações de Pedidos**.
29. Informe o **Código da situação no E-commerce** e selecione a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
30. Ligue **Permite retroceder situação** só se a situação puder voltar.
31. Adicione o mapeamento.

   ![Mapeamento de situações de pedidos](screenshots/9.png)

32. Abra **Formas de Recebimento**.
33. Ligue **Importar forma de recebimento nos pedidos** se os pedidos devem trazer a forma da loja.
34. Selecione a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**.

   ![Mapeamento de formas de recebimento](screenshots/10.png)

35. Abra **Formas de Frete**.
36. Informe a **Forma de envio** da loja, selecione a **Forma de frete** já cadastrada no ERP e informe o **Código na integração**.

   ![Mapeamento de formas de frete](screenshots/11.png)

37. Abra **Categorias**.
38. Ao lado do **Código da categoria no E-commerce**, clique no ícone de corrente.
39. Em **Pesquise a categoria ou selecione abaixo**, busque ou selecione a categoria da loja.
40. Clique em **Atribuir categoria**.

   ![Painel de categorias da loja](screenshots/15.png)

41. Clique em **Salvar**. A configuração do conector fica gravada e a aba **Conexão** mostra a integração conectada.

## Resultado
O card do canal em **Integrações** passa a oferecer **gerenciar**, e a aba **Conexão** mostra a integração conectada. Estoque, preços, produtos, pedidos e mapeamentos seguem o que você definiu nas abas.

## Informações adicionais
- **Conforme lista de preços** exibe o seletor de lista. **Conforme regras de preço** exibe percentual, forma de aplicação e **Adicionar regra de preço e pesos**.
- Ligar **Natureza diferente para contribuintes do ICMS** exibe um segundo seletor de natureza.
