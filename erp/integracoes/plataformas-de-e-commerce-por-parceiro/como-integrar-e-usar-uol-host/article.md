# Como integrar e usar UOL Host

A integração do **UOL Host** liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O canal **UOL Host** precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado no card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione **UOL Host** no grupo de plataformas de e-commerce.
4. Clique em **instalar** e avance até a etapa **Conexão**.
5. Preencha o acesso da loja.
6. Na etapa de preços, escolha a regra de utilização de preços, como percentual em regras de preço.

### Configurar o conector

Os campos abaixo não são obrigatórios.

1. Em **Início > Integrações**, no card do canal já instalado, clique em **gerenciar**.
2. Na aba **Conexão**, confira o nome da integração e a situação. Em **Nome da integração no ERP**, informe o nome da loja no ERP, se quiser alterá-lo.

#### Regras de estoque

3. Na aba **Produtos**, abra **Regras de Estoque**.
4. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
5. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
6. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

#### Preços

7. Em **Produtos**, abra **Preços**.
8. Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
9. Se escolher **Conforme lista de preços**, selecione a lista em **Lista de preços utilizada nos produtos**.
10. Se escolher **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
11. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete.

#### Fluxo de produtos

12. Em **Produtos**, abra **Fluxo de Produtos**.
13. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
14. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
15. Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
16. Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o código na importação.

#### Fluxo de pedidos

17. Na aba **Pedidos**, abra **Fluxo de Pedidos**.
18. Ajuste os interruptores **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

#### Dados fiscais

20. Em **Pedidos**, abra **Dados Fiscais**.
21. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
22. Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
23. Ligue **Natureza diferente para contribuintes do ICMS** se a venda para contribuinte usar outra natureza e selecione essa natureza no segundo seletor.

#### Custos

24. Em **Pedidos**, abra **Custos**.
25. Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
26. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

27. Na aba **Mapeamentos**, abra **Situações de Pedidos**.
28. Informe **Código da situação no E-commerce** com o código da loja. Não reutilize códigos já gravados.
29. Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
30. Ajuste **Permite retroceder situação** se a situação puder voltar.
31. Abra **Formas de Recebimento**.
32. Ajuste **Importar forma de recebimento nos pedidos**.
33. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
34. Abra **Formas de Frete**.
35. Informe **Forma de envio**, **Forma de frete** já cadastrada no ERP e **Código na integração**.
36. Abra **Categorias**.
37. Clique no ícone de corrente ao lado do código da categoria no ecommerce.
38. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.
39. Clique em **Atribuir categoria**. O código também pode ser informado em **Código da categoria no E-commerce**.
40. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do canal passa a oferecer **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
