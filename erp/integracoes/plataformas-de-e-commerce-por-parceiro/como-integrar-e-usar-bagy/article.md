# Como integrar e usar Bagy

A integração da Bagy liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias. No catálogo, o canal aparece como **Bagy (BETA)** e como **Bagy 3.0**.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Não é recomendado usar **Automático ao salvar a nota fiscal** em **Lançamento de estoque para saídas** quando a reserva de estoque está habilitada.
- Depósito de empresa conectada sem envio de dados não entra no saldo enviado à loja.
- O mapeamento usa situações, formas de recebimento, formas de frete e categorias já cadastradas no ERP, além dos códigos da loja.
- Os campos desta configuração não são obrigatórios.

## Instruções
### Instalar a Bagy

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. No grupo de plataformas de e-commerce, selecione **Bagy (BETA)** ou **Bagy 3.0**.
4. Clique em **instalar**.
5. Na etapa **Conexão**, preencha o acesso da loja.

### Configurar o conector

1. Acesse **Início > Integrações**.
2. No card da Bagy, clique em **gerenciar**.
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.
4. Na aba **Produtos**, abra **Regras de Estoque**.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
8. Abra **Preços**.
9. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
10. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
11. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais, como 10,00.
12. Em **Forma para aplicar os valores adicionais**, escolha **Base simples** ou **Base por dentro**.
13. Clique em **Adicionar regra de preço e pesos**.
14. Defina a regra como **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso de/até e valor do frete, como até R$ 150,00, de 0,500 kg até 2,000 kg e frete de R$ 15,00.
15. Abra **Fluxo de Produtos**.
16. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
17. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
18. Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
19. Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.
20. Na aba **Pedidos**, abra **Fluxo de Pedidos**.
21. Ajuste os interruptores **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
22. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
23. Abra **Dados Fiscais**.
24. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
25. Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
26. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a outra natureza no seletor que aparece.
27. Abra **Custos**.
28. Informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
29. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.
30. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
31. Informe o **Código da situação no E-commerce**. Não use códigos já gravados.
32. Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
33. Ajuste **Permite retroceder situação**.
34. Abra **Formas de Recebimento**.
35. Ajuste **Importar forma de recebimento nos pedidos**.
36. Selecione a **Forma padrão**.
37. Em **Meio**, escolha **Banco** ou **Gateway**.
38. Selecione o **Meio de recebimento** e a **Categoria financeira padrão**.
39. Abra **Formas de Frete**.
40. Informe a **Forma de envio**, selecione a **Forma de frete** já cadastrada no ERP e informe o **Código na integração**.
41. Abra **Categorias**.
42. Informe o **Código da categoria no E-commerce** ou clique no ícone de corrente ao lado do código.
43. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.
44. Clique em **Atribuir categoria**.
45. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card da Bagy em **Início > Integrações** oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
