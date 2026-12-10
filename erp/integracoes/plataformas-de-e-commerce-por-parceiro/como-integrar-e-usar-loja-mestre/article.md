# Como integrar e usar Loja Mestre

A integração da Loja Mestre liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- A Loja Mestre precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalada no card com **gerenciar**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione a Loja Mestre no grupo de plataformas de e-commerce.
4. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.
5. Na etapa de preços, escolha a regra, como percentual em regras de preço, e confirme a instalação no assistente.

### Gerenciar a integração

1. Acesse **Início > Integrações**.
2. No card da Loja Mestre, clique em **gerenciar**.
3. Na aba **Conexão**, confira o nome da integração e a situação. O campo **Nome da integração no ERP** não é obrigatório.

#### Regras de estoque

4. Na aba **Produtos**, abra **Regras de Estoque**. Os campos abaixo não são obrigatórios.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

#### Preços

8. Em **Preços**, escolha a **Regra de utilização de preços**: **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. O campo não é obrigatório.
9. Se escolher **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
10. Se escolher **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
11. Clique em **Adicionar regra de preço e pesos** para incluir **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete.

#### Fluxo de produtos

12. Em **Fluxo de Produtos**, ajuste os campos abaixo. Nenhum é obrigatório.
13. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
14. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
15. Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse prazo.
16. Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o código na importação.

#### Pedidos

17. Na aba **Pedidos**, abra **Fluxo de Pedidos**. Os interruptores abaixo não são obrigatórios.
18. Ajuste **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
19. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
20. Em **Dados Fiscais**, escolha o **Envio de dados da NFe**: **Automático ao autorizar nota fiscal** ou **Manual**.
21. Selecione a **Natureza de operação para venda** entre as naturezas já cadastradas.
22. Se ligar **Natureza diferente para contribuintes do ICMS**, selecione a outra natureza no seletor que aparece.
23. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal, se quiser. Escolha a **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**. Esses campos não são obrigatórios.

#### Mapeamentos

24. Na aba **Mapeamentos**, relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**. Os campos não são obrigatórios.
25. Em situações, informe o **Código da situação no E-commerce** enviado pela loja, sem reutilizar códigos já gravados, e a **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Ajuste **Permite retroceder situação** se quiser.
26. Em recebimento, ajuste **Importar forma de recebimento nos pedidos**, a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** já cadastrado e a **Categoria financeira padrão**.
27. Em frete, informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.
28. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no e-commerce.
29. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.
30. Clique em **Atribuir categoria**.
31. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
O card da Loja Mestre instalada oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.
