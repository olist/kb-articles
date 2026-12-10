# Como integrar e usar Visual E-commerce

A integração do Visual E-commerce liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal em **Início > Integrações** e ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias usam cadastros já existentes no ERP e os códigos da loja.
- No mapeamento de situações, não reutilize um código já gravado.
- Com a reserva de estoque habilitada, não use o lançamento automático ao salvar a nota fiscal.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione o Visual E-commerce no grupo de plataformas de e-commerce.

   ![Etapa Conexão da instalação do Anyshop.](screenshots/13.png)
4. Clique em **instalar**.

   ![Passo 02/02 de preços do Anyshop, com Conforme regras de preço e percentual 10,0](screenshots/14.png)
5. Na etapa **Conexão**, preencha o acesso da loja.
6. Na etapa de preços, escolha a **Regra de utilização de preços**. Se usar **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas decimais, como 10,00, e confirme a etapa para concluir a instalação.

### Ajustar o conector

1. Acesse **Início > Integrações**.
2. No card do Visual E-commerce, clique em **gerenciar**.

   ![Aba Conexão do Yampi com nome da integração, situação conectada, ajuda e Salvar.](screenshots/1.png)
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório.

   ![Produtos > Regras de Estoque: radios de atualização, depósitos e lançamento de s](screenshots/2.png)

   ![Produtos > Preços com as três regras de utilização de preços.](screenshots/3.png)

   ![Modal de regra de preço e peso por faixa, com limite de preço, antes de salvar.](screenshots/4.png)

   ![Produtos > Fluxo de Produtos: imagens, dias de preparação e atualização de SKU.](screenshots/5.png)
4. Na aba **Produtos**, abra **Regras de Estoque** e ajuste o envio e o lançamento. Nenhum campo é obrigatório.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**.
 - Marque **Utilizar estoque de segurança** se quiser reservar saldo antes do envio.

   ![Pedidos > Fluxo de Pedidos com interruptores, regra de pagamento e botão Sem int](screenshots/6.png)

   ![Pedidos > Dados Fiscais: envio da NFe e natureza de operação.](screenshots/7.png)

   ![Pedidos > Custos: valor fixo, taxa e base da comissão.](screenshots/8.png)
5. Ainda em **Produtos**, abra **Preços**.
 - Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
 - Em **Conforme lista de preços**, selecione a **Lista de preços utilizada nos produtos**.
 - Em **Conforme regras de preço**, informe o **Percentual** com vírgula e duas casas e a **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**.
 - Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**, com limite de preço, valor até, peso de/até e valor do frete.

   ![Mapeamentos > Situações de Pedidos, com situações do ERP e adicionar mapeamento.](screenshots/9.png)

   ![Mapeamentos > Formas de Recebimento, com importação, meio Banco ou Gateway e víd](screenshots/10.png)

   ![Mapeamentos > Formas de Frete, com forma de envio, forma de frete, código e ajud](screenshots/11.png)
6. Ainda em **Produtos**, abra **Fluxo de Produtos**.
 - Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
 - Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
 - Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios.
7. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ligue ou desligue o que a loja deve fazer. Nenhum campo é obrigatório.
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
 - Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
8. Ainda em **Pedidos**, abra **Dados Fiscais**.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
 - Em **Natureza de operação para venda**, selecione uma natureza já cadastrada.
 - Ligue **Natureza diferente para contribuintes do ICMS** para escolher outra natureza.
9. Ainda em **Pedidos**, abra **Custos**.
 - Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal.
 - Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.
10. Na aba **Mapeamentos**, relacione os cadastros da loja aos do ERP. Os campos não são obrigatórios.
 - Em **Situações de Pedidos**, informe o **Código da situação no E-commerce**, escolha a **Situação no Sistema ERP** e defina se **Permite retroceder situação**. As situações do ERP são **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** e **Em devolução**.
 - Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos**, defina a **Forma padrão**, o **Meio** (**Banco** ou **Gateway**), o **Meio de recebimento** e a **Categoria financeira padrão**.
 - Em **Formas de Frete**, informe a **Forma de envio**, a **Forma de frete** e o **Código na integração**.
 - Em **Categorias**, informe o **Código da categoria no E-commerce** ou use o seletor do passo seguinte.
11. Clique em **Salvar**. A configuração do conector fica gravada.

### Mapear uma categoria

1. Em **Mapeamentos > Categorias**, clique no ícone de corrente ao lado do código da categoria no ecommerce.
2. No painel **Categorias**, pesquise em **Pesquise a categoria ou selecione abaixo** ou selecione a categoria da loja.

   ![Painel Categorias aberto pelo ícone de corrente, com Acessórios selecionado e os](screenshots/15.png)
3. Clique em **Atribuir categoria**. A categoria escolhida entra no mapeamento.

## Resultado
O card do canal em **Integrações** passa a oferecer **gerenciar**. Na aba **Conexão**, a situação mostra a integração conectada.
