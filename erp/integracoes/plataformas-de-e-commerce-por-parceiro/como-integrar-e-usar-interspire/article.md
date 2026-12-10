# Como integrar e usar Interspire

A integração liga a loja Interspire ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O Interspire precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado no card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use lançamento automático de estoque ao salvar a nota.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione o Interspire no grupo de plataformas de e-commerce.
3. Clique em **instalar** e avance até a etapa **Conexão**.
4. Preencha o acesso da loja.
5. Na etapa de preços, escolha a **Regra de utilização de preços**. Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas, como 10,00.
6. No card do Interspire já instalado, clique em **gerenciar**.
7. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório.

#### Regras de estoque

8. Abra a aba **Produtos** e ajuste **Regras de Estoque**.
9. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. O campo não é obrigatório.
10. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
11. Marque **Utilizar estoque de segurança** se quiser usar esse saldo. A opção não é obrigatória.

#### Preços

12. Em **Preços**, defina a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
13. Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
14. Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
15. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso **De** e **Até** e o valor do frete, como até R$ 150,00, de 0,500 kg até 2,000 kg e frete R$ 15,00.

#### Fluxo de produtos

16. Em **Fluxo de Produtos**, defina **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
17. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
18. Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser essas opções. Nenhuma é obrigatória.

#### Pedidos

19. Abra a aba **Pedidos** e ajuste **Fluxo de Pedidos**.
20. Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
21. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
22. Em **Dados Fiscais**, defina **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**.
23. Selecione a **Natureza de operação para venda** entre as naturezas já cadastradas.
24. Ligue **Natureza diferente para contribuintes do ICMS** se a venda precisar de outra natureza e selecione essa natureza no segundo seletor.
25. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal.
26. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

27. Abra a aba **Mapeamentos**.
28. Em **Situações de Pedidos**, informe o **Código da situação no E-commerce** enviado pela loja e não reuse um código já gravado.
29. Selecione a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
30. Ajuste **Permite retroceder situação**.
31. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma no pedido.
32. Selecione a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**.
33. Em **Formas de Frete**, informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.
34. Em **Categorias**, informe o **Código da categoria no E-commerce** ou clique no ícone de corrente ao lado do código.
35. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja.
36. Clique em **Atribuir categoria**.
37. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card do Interspire passa a oferecer **gerenciar**. Na aba **Conexão**, você consulta a situação da integração.
