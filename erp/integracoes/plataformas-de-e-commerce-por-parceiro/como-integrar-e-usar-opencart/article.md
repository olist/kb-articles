# Como integrar e usar OpenCart

A integração do OpenCart liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias. Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O OpenCart precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o OpenCart no grupo de plataformas de e-commerce.
4. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.
5. Na etapa de preços, escolha a **Regra de utilização de preços**. As opções são **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
6. Em **Início > Integrações**, no card do OpenCart já instalado, clique em **gerenciar**.
7. Na aba **Conexão**, confira o nome da integração e a situação. Se quiser, preencha **Nome da integração no ERP**. O campo é opcional. A tela pode exibir o aviso **Verificando autenticação**.

#### Produtos

8. Na aba **Produtos**, abra **Regras de Estoque** e ajuste os campos opcionais.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser usar essa opção.
9. Em **Preços**, escolha a **Regra de utilização de preços**. O campo é opcional.
 - Em **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe **Percentual** com vírgula decimal e duas casas e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
 - Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso de/até e valor do frete. Use **R$** nos valores em reais.
10. Em **Fluxo de Produtos**, ajuste os campos opcionais.
 - Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
 - Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** se quiser enviar esse dado.
 - Marque **Na importação, atualizar Código (SKU)** se quiser atualizar o SKU na importação.

#### Pedidos

11. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste os interruptores opcionais: **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
12. Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
13. Em **Dados Fiscais**, ajuste os campos opcionais.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
 - Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
 - Ligue **Natureza diferente para contribuintes do ICMS** se a venda ao contribuinte usar outra natureza e selecione essa natureza no segundo seletor.
14. Em **Custos**, informe os campos opcionais.
 - Em **Valor fixo (R$)**, digite o valor com vírgula decimal.
 - Em **Taxa (%)**, digite o percentual com vírgula decimal.
 - Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

15. Na aba **Mapeamentos**, relacione os dados da loja aos cadastros do ERP. Os campos são opcionais.
 - Em **Situações de Pedidos**, informe **Código da situação no E-commerce** com um código da loja que ainda não esteja gravado. Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Ajuste **Permite retroceder situação** se quiser permitir o retorno da situação.
 - Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos** se quiser importar a forma nos pedidos. Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
 - Em **Formas de Frete**, informe **Forma de envio**, **Forma de frete** já cadastrada no ERP e **Código na integração**.
16. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
17. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.
18. Clique em **Atribuir categoria**.
19. Clique em **Salvar**. O botão grava a configuração do conector.

## Resultado
O card do OpenCart em **Início > Integrações** passa a oferecer **gerenciar**. Na aba **Conexão**, a integração aparece conectada.
