# Como integrar e usar VirtUOL

A integração do VirtUOL liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O VirtUOL precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado como card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o VirtUOL no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão**.
5. Preencha o acesso da loja.
6. No card do VirtUOL já instalado, clique em **gerenciar**.
7. Na aba **Conexão**, confira o nome da integração e a situação. **Nome da integração no ERP** não é obrigatório.
8. Na aba **Produtos**, abra **Regras de Estoque**. Os campos não são obrigatórios.
9. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
11. Marque **Utilizar estoque de segurança** se quiser reservar saldo antes do envio à loja.
12. Em **Preços**, defina a **Regra de utilização de preços**. O campo não é obrigatório. Escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
13. Se escolher **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
14. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula decimal e **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
15. Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso de/até e valor do frete. Esses campos não são obrigatórios. Use R$ no valor em reais e vírgula decimal.
16. Em **Fluxo de Produtos**, ajuste o envio e a importação de produtos. Os campos não são obrigatórios.
17. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
18. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
19. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.
20. Na aba **Pedidos**, abra **Fluxo de Pedidos**. Os interruptores não são obrigatórios: **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
21. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**. O campo não é obrigatório.
22. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**. Selecione **Natureza de operação para venda** entre as naturezas já cadastradas. Os campos não são obrigatórios.
23. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte usar outra natureza e selecione essa natureza.
24. Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**. Os campos não são obrigatórios.
25. Na aba **Mapeamentos**, abra **Situações de Pedidos**. Informe **Código da situação no E-commerce** com o código da loja e não reutilize um código já gravado. Selecione **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Use **Permite retroceder situação** se a situação puder voltar. Os campos não são obrigatórios.
26. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma do pedido. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**. Os campos não são obrigatórios.
27. Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** já cadastrada no ERP e **Código na integração**. Os campos não são obrigatórios.
28. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
29. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja. **Código da categoria no E-commerce** não é obrigatório e pode ser texto livre ou preenchido por esse seletor.
30. Clique em **Atribuir categoria**.
31. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do VirtUOL passa a oferecer **gerenciar**. Na aba **Conexão**, você confere a situação da integração.

## Informações adicionais
- Na aba **Conexão**, pode aparecer o aviso **Verificando autenticação**.
