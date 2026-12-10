# Como integrar e usar JetNEO

A integração do JetNEO liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Os campos da configuração não são obrigatórios.

## Instruções
#### Instalar JetNEO

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione JetNEO no grupo de plataformas de e-commerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.

#### Conferir a conexão

4. No card do JetNEO já instalado, clique em **gerenciar**.
5. Na aba **Conexão**, confira **Nome da integração no ERP** e a situação da conexão.

#### Ajustar produtos

6. Na aba **Produtos**, abra **Regras de Estoque**.
7. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
8. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
9. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
10. Abra **Preços** e, em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
11. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
12. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
13. Clique em **Adicionar regra de preço e pesos** e defina **Valor fixo** ou **Por faixa de peso**, com limite de preço máximo, valor até, peso de/até e valor do frete, se precisar.
14. Abra **Fluxo de Produtos**.
15. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

#### Ajustar pedidos

18. Na aba **Pedidos**, abra **Fluxo de Pedidos**.
19. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
20. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
21. Abra **Dados Fiscais**.
22. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
23. Selecione **Natureza de operação para venda**.
24. Ligue **Natureza diferente para contribuintes do ICMS** e selecione a segunda natureza, se a venda exigir outra natureza.
25. Abra **Custos**.
26. Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
27. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapear cadastros

28. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
29. Informe **Código da situação no E-commerce** com o código da loja, sem repetir um código já gravado, e selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
30. Ligue **Permite retroceder situação** só se a situação puder voltar.
31. Abra **Formas de Recebimento**.
32. Ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma do pedido.
33. Selecione **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
34. Abra **Formas de Frete**.
35. Informe **Forma de envio**, selecione **Forma de frete** e informe **Código na integração**.
36. Abra **Categorias** e clique no ícone de corrente ao lado do código da categoria.
37. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.
38. Clique em **Atribuir categoria**.
39. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card do JetNEO fica disponível em **Início > Integrações** com **gerenciar**, e a aba **Conexão** mostra a integração conectada.
