# Como integrar e usar E-Com Plus

A integração do E-Com Plus liga a loja ao ERP da Olist para sincronizar estoque, preços e produtos, importar pedidos e mapear situações, recebimento, frete e categorias.

Você instala o canal e, em seguida, ajusta o conector nas abas **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.

## Importante
- Situações, formas de recebimento, formas de frete e categorias mapeadas usam cadastros já existentes no ERP e os códigos da loja.
- Com a reserva de estoque habilitada, não use o lançamento automático de estoque ao salvar a nota.
- Uma empresa conectada sem envio de dados fica de fora dos saldos dos depósitos enviados à loja.

## Instruções
### Instalar o canal

1. Acesse **Início > Integrações**.
2. Escolha **adicionar integração**.
3. Selecione o E-Com Plus no grupo de plataformas de ecommerce.

   ![Etapa Conexão da instalação do Anyshop.](screenshots/13.png)
4. Siga **instalar** até a etapa **Conexão**.

   ![Passo 02/02 de preços do Anyshop, com Conforme regras de preço e percentual 10,0](screenshots/14.png)
5. Preencha o acesso da loja.
6. Na etapa de preços, escolha a regra de utilização de preços. O assistente deixa a conexão e a regra de preço prontas para a confirmação final da instalação.

### Gerenciar o canal

1. Acesse **Início > Integrações**.
2. No card do E-Com Plus, escolha **gerenciar**.

   ![Aba Conexão do Yampi com nome da integração, situação conectada, ajuda e Salvar.](screenshots/1.png)
3. Na aba **Conexão**, confira o **Nome da integração no ERP** e a situação da conexão. O nome não é obrigatório.

   ![Produtos > Regras de Estoque: radios de atualização, depósitos e lançamento de s](screenshots/2.png)

   ![Produtos > Preços com as três regras de utilização de preços.](screenshots/3.png)

   ![Modal de regra de preço e peso por faixa, com limite de preço, antes de salvar.](screenshots/4.png)

   ![Produtos > Fluxo de Produtos: imagens, dias de preparação e atualização de SKU.](screenshots/5.png)
4. Na aba **Produtos**, abra **Regras de Estoque**.
 - Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. O campo não é obrigatório.
 - Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**. O campo não é obrigatório.
 - Marque **Utilizar estoque de segurança** se quiser usar essa reserva. A caixa não é obrigatória.

   ![Pedidos > Fluxo de Pedidos com interruptores, regra de pagamento e botão Sem int](screenshots/6.png)

   ![Pedidos > Dados Fiscais: envio da NFe e natureza de operação.](screenshots/7.png)

   ![Pedidos > Custos: valor fixo, taxa e base da comissão.](screenshots/8.png)
5. Ainda em **Produtos**, abra **Preços**.
 - Em **Regra de utilização de preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**. O campo não é obrigatório.
 - Com **Conforme lista de preços**, selecione **Lista de preços utilizada nos produtos**. O campo não é obrigatório.
 - Com **Conforme regras de preço**, informe **Percentual** com vírgula e duas casas decimais e escolha **Forma para aplicar os valores adicionais**: **Base simples** ou **Base por dentro**. Os campos não são obrigatórios.
 - Clique em **Adicionar regra de preço e pesos** para definir **Valor fixo** ou **Por faixa de peso**. Você pode informar limite de preço máximo, valor até, peso de/até e valor do frete, com valores em R$ e vírgula decimal. A regra não é obrigatória.

   ![Mapeamentos > Situações de Pedidos, com situações do ERP e adicionar mapeamento.](screenshots/9.png)

   ![Mapeamentos > Formas de Recebimento, com importação, meio Banco ou Gateway e víd](screenshots/10.png)

   ![Mapeamentos > Formas de Frete, com forma de envio, forma de frete, código e ajud](screenshots/11.png)
6. Ainda em **Produtos**, abra **Fluxo de Produtos**.
 - Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**. O campo não é obrigatório.
 - Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**. O campo não é obrigatório.
 - Marque **Enviar dias para preparação ao sincronizar** e **Na importação, atualizar Código (SKU)** se quiser esses envios. As caixas não são obrigatórias.
7. Na aba **Pedidos**, abra **Fluxo de Pedidos** e ajuste os interruptores. Nenhum é obrigatório.
 - **Formatar nome dos contatos**
 - **Importar valor do frete**
 - **Sincronização automática de pedidos**
 - **Enviar e-mail ao alterar situação**
 - **Importar cashback como desconto**
 - **Enviar rastreamento ao marcar enviado**
 - **Marcar pedido como entregue**
 - Em **Valores diferentes entre nota e pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal de venda (Recomendado)** ou **Considerar pagamento como Não integrado**.
8. Ainda em **Pedidos**, abra **Dados Fiscais**.
 - Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**. O campo não é obrigatório.
 - Em **Natureza de operação para venda**, selecione uma natureza já cadastrada. O campo não é obrigatório.
 - Ligue **Natureza diferente para contribuintes do ICMS** para informar outra natureza no segundo seletor. O campo não é obrigatório.
9. Ainda em **Pedidos**, abra **Custos**.
 - Informe **Valor fixo (R$)** e **Taxa (%)** com vírgula decimal. Os campos não são obrigatórios.
 - Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**. O campo não é obrigatório.
10. Na aba **Mapeamentos**, relacione os cadastros da loja. Nenhum campo da tabela é obrigatório.
 - Em **Situações de Pedidos**, informe **Código da situação no E-commerce** com o código da loja, sem repetir códigos já gravados, e escolha **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**. Ajuste **Permite retroceder situação** se a situação puder voltar.
 - Em **Formas de Recebimento**, ligue **Importar forma de recebimento nos pedidos**, informe **Forma padrão**, escolha **Meio** como **Banco** ou **Gateway**, selecione **Meio de recebimento** e **Categoria financeira padrão**.
 - Em **Formas de Frete**, informe **Forma de envio**, selecione **Forma de frete** já cadastrada no ERP e informe **Código na integração**.
 - Em **Categorias**, informe **Código da categoria no E-commerce**.
11. Clique em **Salvar** para gravar a configuração do conector.

### Mapear categoria pelo seletor

1. Acesse **Início > Integrações** e, no card do E-Com Plus, escolha **gerenciar**.
2. Abra **Mapeamentos > Categorias**.

   ![Painel Categorias aberto pelo ícone de corrente, com Acessórios selecionado e os](screenshots/15.png)
3. Clique no ícone de corrente ao lado do código da categoria no ecommerce.
4. Em **Pesquise a categoria ou selecione abaixo**, pesquise ou selecione a categoria da loja.
5. Clique em **atribuir categoria** para confirmar a categoria escolhida.

## Resultado
Depois de instalar, o card do canal oferece **gerenciar** e a aba **Conexão** mostra a integração conectada. Ao salvar, a configuração do conector fica gravada. Na Conexão pode aparecer o aviso **Verificando autenticação**.
