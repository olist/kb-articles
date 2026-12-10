# Como integrar e usar Uappi

A integração liga a loja Uappi ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- Com a reserva de estoque habilitada, evite o lançamento automático de estoque ao salvar a nota.

## Instruções
### Instalar a Uappi

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione **Uappi** no grupo de plataformas de e-commerce.
3. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.
4. Na etapa de preços, escolha a regra de utilização, como percentual em **Conforme regras de preço**.

### Configurar o conector

1. Em **Início > Integrações**, no card da Uappi, clique em **gerenciar**.
2. Na aba **Conexão**, confira o nome da integração e a situação.
3. Na aba **Produtos**, abra **Regras de Estoque** e defina:
 - **Atualizar estoque na loja virtual a partir do ERP**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - **Lançamento de estoque para saídas**: **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - **Utilizar estoque de segurança**: marque se quiser usar o estoque de segurança.
4. Em **Preços**, escolha a **Regra de utilização de preços**:
 - **Preço fixo**.
 - **Conforme lista de preços**: selecione a **Lista de preços utilizada nos produtos**.
 - **Conforme regras de preço**: informe o **Percentual** com vírgula e duas casas, a **Forma para aplicar os valores adicionais** (**Base simples** ou **Base por dentro**) e clique em **Adicionar regra de preço e pesos**.
5. Na regra de preço e peso, escolha **Valor fixo** ou **Por faixa de peso**. Você pode definir limite de preço máximo, valor até, peso de/até e valor do frete.
6. Em **Fluxo de Produtos**, ajuste:
 - **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**.
 - **Ao importar produtos**: **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - **Enviar dias para preparação ao sincronizar**.
 - **Na importação, atualizar Código (SKU)**.
7. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ligue o que a loja deve fazer: **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
8. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
9. Em **Dados Fiscais**, defina o **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**, selecione a **Natureza de operação para venda** e, se precisar, ligue **Natureza diferente para contribuintes do ICMS** e selecione a outra natureza.
10. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal e escolha a **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.
11. Na aba **Mapeamentos**, relacione os cadastros da loja aos do ERP. Nenhum desses campos é obrigatório.
 - Em **Situações de Pedidos**, informe o **Código da situação no E-commerce**, escolha a **Situação no Sistema ERP** e defina se **Permite retroceder situação**.
 - Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos**, escolha a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
 - Em **Formas de Frete**, informe a **Forma de envio**, a **Forma de frete** e o **Código na integração**.
12. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce, pesquise ou selecione a categoria e clique em **Atribuir categoria**.
13. Clique em **Salvar**. A configuração do conector fica gravada.

## Resultado
O card da Uappi em **Integrações** oferece **gerenciar**. Na aba **Conexão**, a situação mostra a integração conectada.
