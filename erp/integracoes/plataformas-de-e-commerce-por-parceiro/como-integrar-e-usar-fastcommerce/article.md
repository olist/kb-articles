# Como integrar e usar Fastcommerce

A integração do Fastcommerce liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Em **Início > Integrações**, você instala o canal e ajusta a integração nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Se a reserva de estoque estiver habilitada, não use o lançamento automático ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos enviados à loja.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Os campos da integração não são obrigatórios.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione Fastcommerce no grupo de plataformas de e-commerce.
4. Clique em **instalar**.
5. Na etapa **Conexão**, preencha o acesso da loja.
6. No card do Fastcommerce, clique em **gerenciar**.
7. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão. Pode aparecer o aviso **Verificando autenticação**.

#### Regras de estoque

8. Abra **Produtos > Regras de Estoque**.
9. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
11. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

#### Preços

12. Abra **Produtos > Preços**.
13. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
14. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
15. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas, como 10,00, e escolha **Base simples** ou **Base por dentro** em **Forma para aplicar os valores adicionais**.
16. Clique em **Adicionar regra de preço e pesos**.
17. Escolha **Valor fixo** ou **Por faixa de peso** e informe o limite de preço, o valor até, o peso de/até e o valor do frete. Use vírgula nos valores em R$.

#### Fluxo de produtos

18. Abra **Produtos > Fluxo de Produtos**.
19. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
20. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
21. Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
22. Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.

#### Fluxo de pedidos

23. Abra **Pedidos > Fluxo de Pedidos**.
24. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
25. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

#### Dados fiscais e custos

26. Abra **Pedidos > Dados Fiscais**.
27. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
28. Selecione **Natureza de operação para venda**.
29. Ligue **Natureza diferente para contribuintes do ICMS** se a venda ao contribuinte usar outra natureza e selecione essa natureza.
30. Abra **Pedidos > Custos**.
31. Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
32. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

33. Abra **Mapeamentos > Situações de Pedidos**.
34. Informe **Código da situação no E-commerce**. Não use um código já gravado.
35. Selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
36. Ligue **Permite retroceder situação** somente se a situação puder voltar.
37. Abra **Mapeamentos > Formas de Recebimento**.
38. Ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido.
39. Selecione **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
40. Abra **Mapeamentos > Formas de Frete**.
41. Informe **Forma de envio**, selecione **Forma de frete** e informe **Código na integração**.
42. Abra **Mapeamentos > Categorias**.
43. Clique no ícone de corrente ao lado de **Código da categoria no E-commerce**.
44. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria.
45. Clique em **Atribuir categoria**.
46. Clique em **Salvar**. A configuração fica gravada na integração do Fastcommerce.

## Resultado
O card do Fastcommerce em **Início > Integrações** oferece **gerenciar**. A situação da conexão aparece na aba **Conexão**.
