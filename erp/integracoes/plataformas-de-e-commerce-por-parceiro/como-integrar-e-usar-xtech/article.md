# Como integrar e usar XTech

A integração com a XTech liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Não reuse um código de situação que já esteja gravado.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração**.
3. Selecione **XTech** no grupo de plataformas de ecommerce.
4. Siga **instalar** até a etapa **Conexão**.
5. Preencha o acesso da loja.
6. Na etapa de preços, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
7. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
8. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.

### Configurar o canal

1. Acesse **Início > Integrações**.
2. No card da XTech, escolha **gerenciar**.
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. Você pode informar um nome, como Loja Exemplo. O campo não é obrigatório.

#### Produtos

4. Abra **Produtos > Regras de Estoque**.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse saldo. Esses campos não são obrigatórios.
8. Abra **Produtos > Preços**.
9. Escolha a **Regra de utilização de preços**.
10. Para incluir peso ou valor fixo, clique em **Adicionar regra de preço e pesos**.
11. Escolha **Valor fixo** ou **Por faixa de peso**. Na faixa, você pode informar limite de preço máximo, valor até, peso de/até e valor do frete, como até R$ 150,00, de 0,500 kg até 2,000 kg e frete de R$ 15,00.
12. Abra **Produtos > Fluxo de Produtos**.
13. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
14. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
15. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios. Esses campos não são obrigatórios.

#### Pedidos

16. Abra **Pedidos > Fluxo de Pedidos**.
17. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
18. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
19. Abra **Pedidos > Dados Fiscais**.
20. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
21. Selecione a **Natureza de operação para venda** entre as naturezas já cadastradas.
22. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a natureza no segundo campo.
23. Abra **Pedidos > Custos**.
24. Informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
25. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**. Esses campos não são obrigatórios.

#### Mapeamentos

26. Abra **Mapeamentos > Situações de Pedidos**.
27. Informe o **Código da situação no E-commerce** e a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
28. Use **Permite retroceder situação** só se a situação puder voltar.
29. Abra **Mapeamentos > Formas de Recebimento**.
30. Ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido.
31. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
32. Abra **Mapeamentos > Formas de Frete**.
33. Informe a **Forma de envio**, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.
34. Abra **Mapeamentos > Categorias**.
35. Clique no ícone de corrente ao lado do código da categoria no ecommerce.
36. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.
37. Clique em **Atribuir categoria**. O **Código da categoria no E-commerce** não é obrigatório e pode ser texto livre ou vir do seletor.
38. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O canal instalado aparece em **Integrações** com a opção **gerenciar**. Na aba **Conexão**, você consulta o nome da integração e a situação da conexão.
