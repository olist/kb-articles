# Como integrar e usar Magento

A integração liga a loja Magento ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e relacionar situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- Magento precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado como card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.
- No mapeamento de situações, não use códigos já gravados.

## Instruções
### Instalar o conector

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione Magento no grupo de plataformas de e-commerce.
4. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.
5. Na etapa de preços, escolha a regra de utilização de preços.

### Configurar o conector

1. Acesse **Início > Integrações**.
2. No card do Magento, clique em **gerenciar**.
3. Na aba **Conexão**, confira o nome da integração no ERP e a situação da conexão. O nome é opcional.
4. Na aba **Produtos**, abra **Regras de Estoque** e defina como o estoque sai do ERP para a loja:
 - **Atualizar estoque na loja virtual a partir do ERP**: **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**
 - **Lançamento de estoque para saídas**: **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**
 - **Utilizar estoque de segurança**: marque se quiser usar o estoque de segurança
5. Em **Preços**, escolha a **Regra de utilização de preços**:
 - **Preço fixo**
 - **Conforme lista de preços**: selecione a lista em **Lista de preços utilizada nos produtos**
 - **Conforme regras de preço**: informe o **Percentual** com vírgula e duas casas decimais e a **Forma para aplicar os valores adicionais** (**Base simples** ou **Base por dentro**)
6. Se usar regras de preço, clique em **Adicionar regra de preço e pesos** e defina valor fixo ou faixa de peso, com limite de preço, peso de e até e valor do frete, se precisar.
7. Em **Fluxo de Produtos**, ajuste o envio e a importação:
 - **Enviar imagens dos produtos ao sincronizar**: **Sim** ou **Apenas para novos produtos**
 - **Ao importar produtos**: **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**
 - **Enviar dias para preparação ao sincronizar**
 - **Na importação, atualizar Código (SKU)**
8. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste:
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
 - **Valores diferentes entre nota e pagamento**: **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**
9. Em **Dados Fiscais**, defina o **Envio de dados da NFe** como **Automático ao autorizar nota fiscal** ou **Manual**, selecione a **Natureza de operação para venda** e, se precisar, ligue **Natureza diferente para contribuintes do ICMS** e escolha a outra natureza.
10. Em **Custos**, informe o **Valor fixo (R$)** e a **Taxa (%)** com vírgula decimal e escolha a **Base de cálculo da comissão**: **Total da venda** ou **Total da venda sem frete**.
11. Na aba **Mapeamentos**, relacione **Situações de Pedidos**: informe o **Código da situação no E-commerce**, escolha a **Situação no Sistema ERP** e defina se **Permite retroceder situação**.
12. Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser trazer a forma do pedido, escolha a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
13. Em **Formas de Frete**, informe a **Forma de envio** da loja, a **Forma de frete** já cadastrada no ERP e o **Código na integração**.
14. Em **Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce, pesquise ou selecione a categoria e clique em **atribuir categoria**. Você também pode informar o **Código da categoria no E-commerce**.
15. Clique em **Salvar** para gravar a configuração do conector.

## Resultado
Depois de salvar, o card do canal em **Integrações** oferece **gerenciar**, e a aba **Conexão** mostra a situação da integração.
