# Integração com a Tray

A integração com a Tray conecta a loja virtual ao ERP da Olist para sincronizar produtos, preços, estoque e pedidos.

Você informa o nome da integração e o endereço da loja, segue para a autenticação do marketplace e, com a integração instalada, define regras, mapeamentos, status e canais de venda. O caminho fica em **Início > Integrações**.

## Pré-requisitos
- Tenha o endereço da loja na Tray para o campo **Endereço do site**.
- Para revisar a conexão, configurar regras, mapear dados e adicionar canais, a integração Tray já precisa estar instalada.

## Importante
- Os campos da conexão, de **Configurações Adicionais** e do painel de canal não são obrigatórios.
- **conectar com Tray** direciona você para a autenticação padrão do marketplace.
- Solicite à Tray, por ticket de atendimento com o parceiro, o ID de status do pedido antes de escolher os status de rastreio, entrega e NFe.
- A reserva de estoque está habilitada. O lançamento automático ao salvar o pedido não é recomendado.
- Na regra de preço por valor fixo e por faixa de peso, o **Adicional de frete** tem limite máximo de R$ 149,99.
- Em **Custos**, os canais configurados não permitem personalizar a comissão por categoria.
- O código da categoria no ecommerce não é digitado. O vínculo é feito pelo botão **Mapear categoria com o e-commerce**.

## Instruções
### Conectar a loja na instalação

1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração**.
3. Selecione **plataformas de e-commerce**.
4. No card **Tray**, clique em **instalar**.

   ![Catálogo de plataformas de ecommerce com o card Tray e a ação instalar](screenshots/42.png)

5. Em **Conectar Integração**, confira **Nome da integração no ERP**. O nome pode já aparecer como Tray. Informe **Endereço do site**.

   ![Conectar Integração com o nome Tray, endereço vazio e o aviso de autenticação](screenshots/43.png)

6. Clique em **conectar com Tray** somente quando quiser autenticar a loja. Você será direcionado para a autenticação padrão do marketplace.

   ![Conectar Integração com o endereço preenchido e o botão conectar com Tray](screenshots/44.png)

### Revisar a conexão

1. Acesse **Início > Integrações**.
2. No card da integração Tray, clique em **gerenciar**.
3. Abra a aba **Conexão**.
4. No card do canal, clique em **gerenciar**.
5. Ajuste **Nome da integração no ERP** e **Endereço do site**.
6. Clique em **conectar com Tray** se quiser seguir para a autenticação do marketplace. A revisão não exige uma nova instalação pelo catálogo.

### Configurar regras da integração

1. Acesse **Início > Integrações**.
2. No card **Tray**, clique em **gerenciar**.
3. Aguarde **Verificando autenticação**.

#### Regras de estoque

4. Abra **Produtos > Regras de Estoque**.
5. Em **Atualizar estoque na loja virtual a partir do ERP**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
6. Em **Lançamento de estoque para saídas**, escolha uma opção:
 - **Usar configuração padrão da conta**
 - **Manual**
 - automático ao autorizar a NF
 - automático ao salvar a NF
 - automático ao salvar o pedido
 - automático ao marcar enviado
7. Marque, se quiser, **Tornar o produto indisponível ao zerar o estoque** e **Utilizar estoque de segurança**.

#### Preços

8. Abra **Produtos > Preços**.
9. Em **Regra de utilização de preços para o e-commerce**, escolha uma opção:
 - **Preço fixo**
 - **Conforme lista de preços**, e então escolha **Lista de preços utilizada nos produtos**
 - **Conforme regras de preço**, e então informe **Percentual** com vírgula decimal, **Adicional de frete** e **Forma para aplicar os valores adicionais** (**Base simples** ou **Base por dentro**)
10. Em regras de preço, adicione a regra de preço e peso, se quiser usar essa forma.

#### Fluxo de produtos

11. Abra **Produtos > Fluxo de Produtos**.
12. Em **Ao importar produtos**, escolha **Importar imagens como anexos** ou **Apenas importar a URL externa das imagens**.
13. Em **Enviar imagens ao sincronizar**, escolha **Sim** ou **Apenas para novos produtos**.
14. Defina também:
 - **Enviar imagens do produto pai nas variações**
 - **Na importação, ao atualizar produto, atualizar Código (SKU)**
 - **Enviar dias para preparação ao sincronizar**
 - **Enviar o preço de custo ao enviar preço de venda**

#### Fluxo de pedidos

15. Abra **Pedidos > Fluxo de Pedidos**.
16. Defina a sincronização e as opções de frete, contatos, Mercado Livre, despesas, rastreio e entrega:
 - **Sincronização automática de pedidos**
 - **Importar valor do frete**
 - **Formatar nome dos contatos**
 - **Importar apelido do Mercado Livre como marcador**
 - **Importar pedidos do Mercado Livre Fulfillment**
 - **Somar o campo Interest nas despesas**
 - **Enviar rastreamento ao alterar situação para enviado**
 - **Marcar pedido como entregue ao alterar situação**
17. Em **CEP**, escolha **Não**, **Apenas se bairro não está informado** ou **Sempre**.
18. Em **Intermediador**, escolha **Sem intermediador**, um intermediador já cadastrado ou **Adicionar intermediador**.
19. Em **Divergência de pagamento**, escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**.

#### Dados fiscais

20. Abra **Pedidos > Dados Fiscais**.
21. Em **Envio de dados da NFe**, escolha **Automático ao autorizar nota fiscal** ou **Manual**.
22. Em **Natureza de operação para venda**, escolha uma natureza já cadastrada na conta.
23. Marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS** se a venda para contribuinte do ICMS usar outra natureza. Surge um segundo seletor de natureza.

#### Custos

24. Abra **Pedidos > Custos**.
25. Informe o valor fixo, a taxa e a base de cálculo da loja virtual e do marketplace.
26. Em **Base de cálculo da comissão**, escolha **Total da venda** ou **Total da venda sem frete**.
27. Informe valores com vírgula decimal.

#### Notificações

28. Abra **Notificações**.
29. Marque **Enviar e-mail de rastreamento ao alterar situação para enviado** e **Enviar e-mail de entrega ao alterar situação para entregue**, se quiser esses emails.

#### Configurações adicionais

30. Abra **mais > Outros** e clique em **Configurações Adicionais**.
31. Escolha os status da Tray:
 - **ID do status para envio do código de rastreio**
 - **ID do status para marcar pedido como entregue**
 - **ID do status para envio dos dados da NFe**
32. Em **Tipo da impressão de etiqueta**, escolha **PDF** ou **ZPL**.

   ![Configurações Adicionais com os status e o tipo de etiqueta](screenshots/37.png)

33. Clique em **salvar**.

### Mapear situações, recebimentos, fretes e categorias

1. Na integração Tray, abra **Mapeamentos**.
2. Em **Situações de Pedidos**, informe **Código da situação no E-commerce**.
3. Em **Situação no Sistema ERP**, escolha a situação, como **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou uma situação de devolução já cadastrada.
4. Marque **Permite retroceder situação dos pedidos na sincronização**, se quiser permitir o retrocesso na sincronização.
5. Use **Adicionar situações padrão**, se quiser incluir as situações padrão.
6. Em **Formas de Recebimento**, use a opção de importação ou a ação de relacionar a forma. No modal **Relacionar forma de recebimento**, busque por pedido.
7. Em **Formas de Frete**, informe o código da forma de frete no ecommerce.
8. Em **Categorias**, clique em **Mapear categoria com o e-commerce** na linha desejada. Use também **importar categorias do e-commerce**, se quiser trazer as categorias da loja.

### Adicionar canal de venda

1. Na integração Tray, abra **Canais de Venda**.
2. Leia a orientação da tela: os canais distinguem os pedidos quando uma integração sincroniza mais de um canal.

   ![Início da tela Adicionar canais de venda](screenshots/38.png)

3. Clique em **adicionar** no card desejado. Os cards incluem **Sem canal de venda** e **Outro**.

   ![Final de Canais de Venda, com Sem canal de venda e Outro](screenshots/39.png)

4. No painel **Adicionar canal de venda**, informe os dados do canal.

   ![Painel Adicionar canal de venda vazio](screenshots/40.png)

5. Preencha:
 - **Código do canal de venda no e-commerce**
 - **Categoria financeira padrão dos pedidos**, com uma categoria já cadastrada na conta
 - intermediador
 - **Taxa (%)**, com vírgula decimal
 - **Valor mínimo comissão (R$)**, **Valor unitário mínimo (R$)** e **Valor adicional mínimo (R$)**, com vírgula decimal
 - **Base de cálculo da comissão**
 - **Integrador cobra taxa para este canal de venda**, se o integrador cobrar taxa neste canal

   ![Painel Adicionar canal de venda preenchido](screenshots/41.png)

6. Clique em **salvar**.

## Resultado
Em **Conectar Integração**, o nome e o endereço ficam na tela e **conectar com Tray** segue disponível para a autenticação do marketplace. Na integração já instalada, **gerenciar** abre as abas **Conexão**, **Canais de Venda**, **Produtos**, **Pedidos**, **Notificações**, **Mapeamentos** e **mais**.

## Informações adicionais
- **Sem canal de venda** e **Outro** servem para distinguir a origem dos pedidos quando não há um canal específico.
- **Conforme lista de preços** exibe a lista de preços. **Conforme regras de preço** exibe percentual, adicional de frete e a inclusão de regras.
- Marcar natureza diferente para contribuintes do ICMS exibe um segundo seletor de natureza.
