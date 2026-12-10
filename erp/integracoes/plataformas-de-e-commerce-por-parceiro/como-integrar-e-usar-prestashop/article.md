# Como integrar e usar PrestaShop

A integração liga a loja PrestaShop ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- O PrestaShop precisa aparecer em **adicionar integração**, no grupo de plataformas de e-commerce, ou já estar instalado como card com **gerenciar**.
- Situações, formas de recebimento, formas de frete e categorias do mapeamento usam cadastros já existentes no ERP e os códigos da loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração** e selecione PrestaShop no grupo de plataformas de e-commerce.
3. Clique em **instalar** e, na etapa **Conexão**, preencha o acesso da loja.
4. No card do canal instalado, clique em **gerenciar**.
5. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. Na **Conexão** pode aparecer o aviso **Verificando autenticação**.
6. Na aba **Produtos**, ajuste **Regras de Estoque**, **Preços** e **Fluxo de Produtos**.
7. Na aba **Pedidos**, ajuste **Fluxo de Pedidos**, **Dados Fiscais** e **Custos**.
8. Na aba **Mapeamentos**, relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**.
9. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
10. No painel **Categorias**, pesquise ou selecione a categoria da loja em **Pesquise a categoria ou selecione abaixo**.
11. Clique em **Atribuir categoria**.
12. Clique em **Salvar** para gravar a configuração do conector.

   ![Painel Categorias com a categoria selecionada e o botão atribuir categoria](screenshots/15.png)

Os campos abaixo não são obrigatórios.

#### Estoque

- Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
- Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
- Marque **Utilizar estoque de segurança** se quiser usar esse saldo.

#### Preços

- Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
- Com **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
- Com **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
- Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso **De** e **Até** e o valor do frete, em R$.

#### Fluxo de produtos

- Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
- Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
- Marque **Enviar dias para preparação ao sincronizar** para enviar esse prazo.
- Marque **Na importação, atualizar Código (SKU)** para atualizar o código na importação.

#### Fluxo de pedidos

- Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
- Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

#### Dados fiscais e custos

- Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
- Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
- Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza no segundo seletor.
- Em **Custos**, informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
- Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Mapeamentos

- Em situações, informe **Código da situação no E-commerce** com o código da loja e escolha **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
- Ligue **Permite retroceder situação** se a situação puder voltar.
- Ligue **Importar forma de recebimento nos pedidos** para trazer a forma do pedido.
- Informe **Forma padrão**, **Meio** (**Banco** ou **Gateway**), **Meio de recebimento** e **Categoria financeira padrão**.
- No frete, informe **Forma de envio**, **Forma de frete** já cadastrada no ERP e **Código na integração**.
- Na categoria, informe **Código da categoria no E-commerce** ou preencha pelo seletor da corrente.

## Resultado
Depois de salvar, o card do canal instalado oferece **gerenciar**. Na aba **Conexão**, a integração aparece conectada.

## Informações adicionais
- **Conforme lista de preços** exibe o seletor de lista. **Conforme regras de preço** exibe percentual, forma de aplicação e **Adicionar regra de preço e pesos**.
- O ícone de corrente abre o painel **Categorias** para pesquisar e atribuir a categoria da loja antes de salvar o mapeamento.
