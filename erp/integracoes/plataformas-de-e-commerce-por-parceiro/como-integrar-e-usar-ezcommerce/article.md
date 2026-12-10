# Como integrar e usar EZCommerce

A integração do EZCommerce liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e depois ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Pré-requisitos
- Situações, formas de recebimento, formas de frete e categorias já cadastradas no ERP, além dos códigos correspondentes na loja.

## Importante
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração** e selecione EZCommerce no grupo de plataformas de ecommerce.
3. Siga **instalar** até a etapa **Conexão** e preencha o acesso da loja.

   ![Etapa Conexão da instalação do Anyshop.](screenshots/13.png)
4. Na etapa de preços, escolha a regra de utilização de preços.

   ![Passo 02/02 de preços do Anyshop, com Conforme regras de preço e percentual 10,0](screenshots/14.png)

### Configurar o conector

1. Em **Integrações**, no card do canal, escolha **gerenciar**.
2. Na aba **Conexão**, confira o nome da integração e a situação. Em **Nome da integração no ERP**, informe o nome que identifica a loja no ERP.

   ![Aba Conexão do Yampi com nome da integração, situação conectada, ajuda e Salvar.](screenshots/1.png)
3. Na aba **Produtos**, ajuste **Regras de Estoque**, **Preços** e **Fluxo de Produtos**.

   ![Produtos > Regras de Estoque: radios de atualização, depósitos e lançamento de s](screenshots/2.png)

   ![Produtos > Preços com as três regras de utilização de preços.](screenshots/3.png)

   ![Modal de regra de preço e peso por faixa, com limite de preço, antes de salvar.](screenshots/4.png)

   ![Produtos > Fluxo de Produtos: imagens, dias de preparação e atualização de SKU.](screenshots/5.png)
4. Na aba **Pedidos**, ajuste **Fluxo de Pedidos**, **Dados Fiscais** e **Custos**.

   ![Pedidos > Fluxo de Pedidos com interruptores, regra de pagamento e botão Sem int](screenshots/6.png)

   ![Pedidos > Dados Fiscais: envio da NFe e natureza de operação.](screenshots/7.png)

   ![Pedidos > Custos: valor fixo, taxa e base da comissão.](screenshots/8.png)
5. Na aba **Mapeamentos**, relacione **Situações de Pedidos**, **Formas de Recebimento**, **Formas de Frete** e **Categorias**.

   ![Mapeamentos > Situações de Pedidos, com situações do ERP e adicionar mapeamento.](screenshots/9.png)

   ![Mapeamentos > Formas de Recebimento, com importação, meio Banco ou Gateway e víd](screenshots/10.png)

   ![Mapeamentos > Formas de Frete, com forma de envio, forma de frete, código e ajud](screenshots/11.png)
6. Clique em **Salvar**. A configuração do conector fica gravada.

#### Regras de estoque

- Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
- Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
- Marque **Utilizar estoque de segurança** se quiser reservar esse estoque no envio.

#### Preços

- Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
- Com **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**.
- Com **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
- Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**, com limite de preço máximo, valor até, peso de/até e valor do frete.

#### Fluxo de produtos

- Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
- Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
- Marque **Enviar dias para preparação ao sincronizar** para enviar esse prazo.
- Marque **Na importação, atualizar Código (SKU)** para atualizar o código na importação.

#### Fluxo de pedidos

- Ligue ou desligue **Formatar nome dos contatos**, **Importar valor do frete**, **Sincronização automática de pedidos**, **Enviar e-mail ao alterar situação**, **Importar cashback como desconto**, **Enviar rastreamento ao marcar enviado** e **Marcar pedido como entregue**.
- Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.

#### Dados fiscais

- Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
- Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
- Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza nesse caso.

#### Custos

- Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
- Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.

#### Situações, recebimento e frete

- Em **Código da situação no E-commerce**, informe o código da loja. Não reutilize códigos já gravados.
- Em **Situação no Sistema ERP**, escolha **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
- Use **Permite retroceder situação** para permitir ou não o retorno da situação.
- Ligue **Importar forma de recebimento nos pedidos** para trazer a forma da loja.
- Em **Forma padrão**, selecione a forma de recebimento padrão dos pedidos.
- Em **Meio**, escolha **Banco** ou **Gateway** e, em **Meio de recebimento**, a conta ou o gateway já cadastrado.
- Em **Categoria financeira padrão**, selecione a categoria dos lançamentos.
- Em **Forma de envio**, informe o nome da forma de envio da loja.
- Em **Forma de frete**, selecione a forma já cadastrada no ERP.
- Em **Código na integração**, informe o código da forma de frete na loja.
- Em **Código da categoria no E-commerce**, informe o código da categoria na loja.

### Mapear categoria pelo seletor

1. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
2. No painel **Categorias**, pesquise ou selecione a categoria em **Pesquise a categoria ou selecione abaixo**.

   ![Painel Categorias aberto pelo ícone de corrente, com Acessórios selecionado e os](screenshots/15.png)
3. Clique em **Atribuir categoria**. A categoria escolhida entra no mapeamento.

## Resultado
O card do canal instalado oferece **gerenciar**, e a aba **Conexão** mostra a integração conectada.

## Informações adicionais
- **Conforme lista de preços** revela o seletor da lista. **Conforme regras de preço** revela percentual, forma de aplicação e **Adicionar regra de preço e pesos**.
- Ligar **Natureza diferente para contribuintes do ICMS** revela um segundo seletor de natureza.
- Na aba **Conexão** pode aparecer o aviso **Verificando autenticação**.
