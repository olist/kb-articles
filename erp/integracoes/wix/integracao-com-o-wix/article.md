# Integração com o Wix

A integração com o Wix conecta a loja desse canal ao ERP da Olist. Com ela, você nomeia a conexão, autentica a loja e define como produtos, estoque, preços, imagens, pedidos, dados fiscais e mapeamentos de situações, recebimentos, frete e categorias serão tratados.

A conexão nova começa em **Início > Integrações > Adicionar integração**. Uma integração já conectada é ajustada em **gerenciar**.

## Pré-requisitos
- Conta no Wix, para concluir a autenticação.
- Integração Wix já conectada, para usar as abas de configuração.

## Importante
- Listas de preços, naturezas de operação, categorias financeiras, formas de envio e a árvore de categorias usadas nos mapeamentos precisam já estar cadastradas na conta. A tela não cria esses cadastros. No modal de categorias, a lista é a da loja Wix.
- Depósitos de uma empresa conectada que não recebe dados ficam de fora da tabela de estoque.
- Se a conta usa reserva de estoque, evite o lançamento automático de estoque ao salvar.
- Os campos destas telas não são obrigatórios.

## Instruções
### Conectar a loja

1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração**.
3. Busque Wix.
   ![Catálogo de adicionar integração filtrado por Wix, com instalar](screenshots/33.png)
4. Clique em **instalar**.
   ![Tela Conectar Integração com o nome pré-preenchido](screenshots/34.png)
5. Em **Nome da integração no ERP**, informe o nome usado no ERP. O campo já vem preenchido com Wix.
   ![Nome da integração preenchido como Loja Exemplo Wix](screenshots/35.png)
6. Se precisar de orientação antes de autenticar, acesse o link **Acesse a ajuda sobre a integração**. O artigo abre em uma nova aba.
7. Clique em **conectar com Wix**. Você sai do ERP e segue para a autenticação padrão do Wix.

### Configurar a integração conectada

1. Acesse **Início > Integrações** e localize o card Wix.
   ![Card Wix em Minhas Integrações, com gerenciar](screenshots/1.png)
2. Clique em **gerenciar**. A tela **Integração com Wix** abre na aba **Conexão**, com status conectada. Confira **Nome da integração no ERP**. As abas são **Conexão**, **Produtos**, **Pedidos** e **Mapeamentos**.
   ![Aba Conexão com status conectada e nome da integração](screenshots/2.png)

#### Estoque

3. Abra **Produtos > Regras de Estoque**. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**. Inclua os depósitos que entram no envio ou use **Todos Próprios**.
   ![Regras de estoque com atualização de saldo e depósitos](screenshots/3.png)
4. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar a nota fiscal**, **Automático ao salvar a nota fiscal**, **Automático ao salvar o pedido** ou **Automático ao marcar pedido como enviado**. Marque **Utilizar estoque de segurança** se quiser usar esse saldo.
   ![Lançamento de estoque para saídas e estoque de segurança](screenshots/4.png)

#### Preços

5. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
   ![Preços com lista ou regras de preço](screenshots/5.png)
6. Em **Conforme lista de preços**, escolha **Lista de preços utilizada nos produtos** entre **Selecione** e as listas da conta.
7. Em **Conforme regras de preço**, informe **Percentual de acréscimo ou desconto** e **Adicional de frete**. Em **Forma para aplicar os valores adicionais**, escolha **Base simples** ou **Base por dentro**.
   ![Regras de preço com percentual, adicional de frete e forma de aplicação](screenshots/7.png)
8. Clique em **Adicionar regra de preço e pesos**. No modo **Valor fixo**, informe **Para anúncios com preço até** e **Valor adicional**.
   ![Modal de regra de preço no modo Valor fixo](screenshots/8.png)
9. No modo **Por faixa de peso**, marque **Definir um limite de preço máximo** se quiser limitar o preço. Preencha **De** e **Até** em kg e **Valor do frete**. Use **adicionar nova regra** para outra faixa.
   ![Modal por faixa de peso com limite e tabela de frete](screenshots/9.png)
   ![Faixa de peso preenchida no modal](screenshots/10.png)
10. Clique em **Salvar** no modal para gravar a regra. **Cancelar** fecha sem aplicar.

#### Imagens

11. Em **Fluxo de Produtos**, em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**. Em **Enviar imagens dos produtos ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
   ![Fluxo de produtos com opções de importar e enviar imagens](screenshots/11.png)

#### Pedidos

12. Abra **Pedidos > Fluxo de Pedidos**. Ajuste **Sincronização automática de pedidos**, **Interpretador de endereços não estruturados**, **Considerar taxas adicionais nas despesas** e **Enviar rastreamento ao marcar enviado**.
13. Em **Completar endereço a partir do CEP**, escolha **Não**, **Apenas se bairro não está informado** ou **Sempre**.
14. Em **Intermediador**, o valor exibido é **Sem intermediador**.
15. Na divergência de pagamento, escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**.
   ![Fluxo de pedidos com sincronização, endereço, taxas e rastreamento](screenshots/12.png)

#### Dados fiscais

16. Em **Dados Fiscais**, escolha **Natureza de operação para venda**. Ela é a natureza padrão dos pedidos importados. As opções são as naturezas da conta.
   ![Dados fiscais com natureza de venda e opção de contribuinte do ICMS](screenshots/14.png)
17. Marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** se o pedido de contribuinte precisar de outra natureza. Escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza escolhida.
   ![Segunda natureza de operação revelada para contribuintes do ICMS](screenshots/15.png)
18. Clique em **Salvar**.

### Mapear formas de recebimento e de frete

1. Na integração já conectada, acesse **Início > Integrações**, clique em **gerenciar** e abra **Mapeamentos > Formas de Recebimento**.
   ![Formas de recebimento com a importação desmarcada](screenshots/18.png)
2. Marque **Importar forma de recebimento nos pedidos**. A tela também oferece um vídeo explicativo.
3. Escolha **Forma de recebimento padrão** e **Categoria financeira padrão dos pedidos**. A forma padrão inclui **Não definida**, **Dinheiro**, **Cartão de crédito**, **Cartão de débito**, **Boleto**, **Depósito**, **Crediário**, **Vale-troca** e **Pix**, além das formas já cadastradas na conta. A categoria usa as categorias financeiras da conta.
   ![Importação de recebimento habilitada, com padrões e tabela](screenshots/19.png)
4. Clique em **Adicionar forma de recebimento**. Na linha, escolha **Forma de recebimento**. O meio de recebimento não é digitado nessa tabela.
5. No link da coluna **Código na integração**, abra **Relacionar forma de recebimento**.
   ![Modal relacionar forma de recebimento em buscar por pedido](screenshots/20.png)
6. Use **Buscar por pedido**: informe **Identificador do pedido na integração** e clique em **buscar**. Ou clique em **Informar código manualmente**, digite o código e clique em **Selecionar**. **Voltar** retorna à busca. **Cancelar** fecha sem aplicar o código.
   ![Código manual no modal de forma de recebimento](screenshots/22.png)
7. Abra **Mapeamentos > Formas de Frete**. O mapeamento preenche o frete nos pedidos importados. A tela também oferece um vídeo explicativo.
8. Na tabela **Forma de envio**, **Forma de frete** e **Código na integração**, escolha a forma de envio e a forma de frete da conta.
9. Abra o código e use **Relacionar forma de frete**, do mesmo modo: **Buscar por pedido** ou **Informar código manualmente**. Clique em **Selecionar** para aplicar o código.
10. Clique em **Salvar** em **Formas de Recebimento** e em **Formas de Frete**.

### Mapear situações de pedidos e categorias

1. Na integração já conectada, acesse **Início > Integrações**, clique em **gerenciar** e abra **Mapeamentos > Situações de Pedidos**. O mapeamento liga os códigos de situação do canal às situações do ERP. A tela oferece **Adicionar situações padrão**.
   ![Situações de pedidos com tabela e adicionar mapeamento](screenshots/16.png)
2. Marque **Permite retroceder situação dos pedidos na sincronização de situações** se a sincronização puder voltar a situação do pedido.
3. Clique em **Adicionar mapeamento de situação**. Informe **Código da situação no E-commerce** e escolha **Situação no Sistema ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.
   ![Linha de situação com código e situação Em aberto](screenshots/17.png)
4. Clique em **Salvar** em **Situações de Pedidos**.
5. Abra **Mapeamentos > Categorias**. A tabela lista **Categoria no Sistema ERP** e **Código da categoria no E-commerce**.
   ![Tabela de categorias com link para o código no canal](screenshots/30.png)
6. Clique no link da linha. No modal **Categorias**, use **Pesquise a categoria ou selecione abaixo** e selecione a categoria da loja Wix.
   ![Modal de categorias antes de atribuir](screenshots/31.png)
   ![Categoria da loja selecionada no modal](screenshots/32.png)
7. Clique em **Atribuir Categoria**. **Cancelar** fecha sem atribuir. Em seguida, clique em **Salvar** em **Categorias**.

## Resultado
A integração conectada aparece em **Início > Integrações**, no card Wix, com a ação **gerenciar**. Ao abrir, a tela **Integração com Wix** inicia na aba **Conexão**, com status conectada.

## Informações adicionais
- O link **Acesse a ajuda sobre a integração** abre o artigo de configurações e utilização do Wix em uma nova aba.
- **Formas de Recebimento** e **Formas de Frete** oferecem um vídeo explicativo na própria tela.
- Cada área de **Mapeamentos** tem o botão **Salvar**.
