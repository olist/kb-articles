# Como integrar e usar Irroba

A integração liga a loja Irroba ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**. Os campos abaixo não são obrigatórios.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- No código da situação no ecommerce, não use códigos já gravados.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.

## Instruções
### Instalar Irroba

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione **Irroba** no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão**.
5. Preencha o acesso da loja.
6. Na etapa de preços, escolha a regra de preço, como percentual em regras de preço.
7. Confirme a instalação no assistente para concluir a conexão e a regra de preço.

### Ajustar a integração

1. Em **Início > Integrações**, no card da Irroba, clique em **gerenciar**.
2. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.

   ![Aba Conexão com nome da integração, situação conectada e Salvar](screenshots/1.png)

#### Regras de estoque

3. Na aba **Produtos**, abra **Regras de Estoque**.
4. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
5. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
6. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

   ![Regras de estoque com atualização, depósitos e lançamento de saídas](screenshots/2.png)

#### Preços

7. Abra **Preços**.
8. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.

   ![Preços com as três regras de utilização de preços](screenshots/3.png)

9. Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
10. Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais.
11. Em **Forma para aplicar os valores adicionais**, escolha **Base simples** ou **Base por dentro**.
12. Clique em **Adicionar regra de preço e pesos**.
13. Escolha **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete, em R$ e em kg.

   ![Regra de preço e peso por faixa, com limite de preço](screenshots/4.png)

#### Fluxo de produtos

14. Abra **Fluxo de Produtos**.
15. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
18. Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.

   ![Fluxo de produtos com imagens, dias de preparação e SKU](screenshots/5.png)

#### Pedidos

19. Na aba **Pedidos**, abra **Fluxo de Pedidos**.
20. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
21. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos com interruptores e regra de pagamento](screenshots/6.png)

22. Abra **Dados Fiscais**.
23. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
24. Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
25. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte usar outra natureza e selecione essa natureza.

   ![Dados fiscais com envio da NFe e natureza de operação](screenshots/7.png)

26. Abra **Custos**.
27. Informe o **Valor fixo (R$)** com vírgula decimal.
28. Informe a **Taxa (%)** com vírgula decimal.
29. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

   ![Custos com valor fixo, taxa e base da comissão](screenshots/8.png)

#### Mapeamentos

30. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
31. Clique em **adicionar mapeamento**.
32. Informe o **Código da situação no E-commerce**.
33. Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
34. Ligue **Permite retroceder situação** somente se a situação puder voltar.

   ![Situações de pedidos com situações do ERP e adicionar mapeamento](screenshots/9.png)

35. Abra **Formas de Recebimento**.
36. Ligue **Importar forma de recebimento nos pedidos** para trazer a forma no pedido.
37. Selecione a **Forma padrão**.
38. Em **Meio**, escolha **Banco** ou **Gateway**.
39. Selecione o **Meio de recebimento** já cadastrado.
40. Selecione a **Categoria financeira padrão**.

   ![Formas de recebimento com importação e meio Banco ou Gateway](screenshots/10.png)

41. Abra **Formas de Frete**.
42. Informe a **Forma de envio** com o nome usado na loja.
43. Selecione a **Forma de frete** já cadastrada no ERP.
44. Informe o **Código na integração**.

   ![Formas de frete com forma de envio, forma de frete e código](screenshots/11.png)

45. Abra **Categorias**.
46. Clique no ícone de corrente ao lado do **Código da categoria no E-commerce**.
47. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.
48. Clique em **Atribuir categoria** para confirmar a categoria destacada.

   ![Painel Categorias com categoria selecionada e atribuir categoria](screenshots/15.png)

49. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
No card da Irroba em **Início > Integrações**, a opção **gerenciar** abre o conector. Na aba **Conexão**, a situação mostra a integração conectada.
