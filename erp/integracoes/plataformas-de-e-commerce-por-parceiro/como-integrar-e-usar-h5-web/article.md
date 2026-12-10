# Como integrar e usar H5 WEB

A integração do H5 WEB liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**. Dá para nomear a integração, consultar a situação da conexão, definir o saldo enviado, as regras de preço, o fluxo de produtos e de pedidos, os dados fiscais, os custos e os mapeamentos da loja.

## Pré-requisitos
- O H5 WEB precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado como card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione o H5 WEB no grupo de plataformas de e-commerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
4. Na etapa de preços, escolha a regra de utilização de preços.
5. No card do canal já instalado, clique em **gerenciar**.
6. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão.

#### Produtos

7. Abra a aba **Produtos** e ajuste **Regras de Estoque**.
8. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
9. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
10. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
11. Em **Preços**, defina a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
12. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
13. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula decimal e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
14. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete.
15. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar** como **Sim** ou **Apenas para novos produtos**.
16. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
17. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.

#### Pedidos

18. Abra a aba **Pedidos** e ajuste **Fluxo de Pedidos**.
19. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
20. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
21. Em **Dados Fiscais**, defina o **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
22. Selecione a **Natureza de operação para venda**.
23. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a natureza no segundo campo.
24. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
25. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

26. Abra a aba **Mapeamentos** e relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**.
27. Em situações, informe o **Código da situação no E-commerce** enviado pela loja, sem repetir códigos já gravados, e selecione a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
28. Ligue **Permite retroceder situação** só se a situação puder voltar.
29. Em recebimento, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma da loja.
30. Informe a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
31. Em frete, informe a **Forma de envio**, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.
32. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
33. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.
34. Clique em **Atribuir categoria**.
35. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do H5 WEB passa a oferecer **gerenciar**, e a aba **Conexão** mostra a integração conectada.
