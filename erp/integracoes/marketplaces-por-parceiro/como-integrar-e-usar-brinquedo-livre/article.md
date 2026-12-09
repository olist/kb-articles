# Como integrar e usar Brinquedo Livre

No ERP da Olist, a integração com o Brinquedo Livre liga o canal ao ERP para você definir como estoque, preços, produtos e pedidos circulam entre os dois.

A instalação começa em **Início > Integrações**. Depois de conectado, o uso fica no card do canal, em **gerenciar**, nas abas **Conexão**, **Produtos**, **Pedidos** e **Notificações**.

## Pré-requisitos
- Tenha o **Seller Id**, o **CNPJ** e o **E-mail** da loja no Brinquedo Livre.

## Importante
- No **Lançamento de estoque para saídas**, a reserva fica habilitada. O lançamento automático ao salvar não é recomendado.
- Em **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)**, a divergência fica como pagamento não integrado.

## Instruções
### Instalar o Brinquedo Livre

1. Acesse **Início > Integrações**.

   ![Lista Minhas Integrações, com Adicionar integração e cards](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **Brinquedo Livre**.
3. Clique em **instalar**.
4. Em **Conectar Integração**, confira **Nome da integração no ERP**. O **Integrator Id** é exibido e não é editável.
5. Preencha **Seller Id**, **CNPJ** no formato 00.000.000/0001-91 e **E-mail**.
6. Para orientação do canal, acesse o link **Acesse a ajuda sobre a integração**.
7. Clique em **conectar**.

### Configurar produtos

1. Em **Minhas Integrações**, busque o canal em **Pesquise pelo nome da integração**.
2. Clique em **gerenciar**.
3. Abra **Produtos** e entre em **Regras de Estoque**.
4. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.

   ![Regras de estoque, com atualização, depósitos e lançamento de saídas](screenshots/4.png)

5. Se houver tabela de depósitos, defina a regra em cada linha.
6. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, **ao salvar NF**, **ao salvar pedido** ou **ao marcar enviado**.
7. Marque **Utilizar estoque de segurança** se quiser usar esse estoque.
8. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
9. Informe **Percentual** com vírgula decimal e **Adicional de frete** em reais.
10. Em **Base de cálculo do adicional**, escolha **Base simples** ou **Base por dentro**.

   ![Preços, com percentual, adicional de frete e base de cálculo](screenshots/5.png)

11. Para usar regras, clique em **adicionar regra de preço e pesos**.
12. Informe valor fixo, com limite, adicional e valor máximo, ou faixa de peso, com de, até e frete.

   ![Formulário de regra de preço e pesos](screenshots/6.png)

13. Em **Fluxo de Produtos**, marque **Enviar dias para preparação ao sincronizar** se quiser enviar esses dias na sincronização.

   ![Fluxo de produtos, com dias para preparação](screenshots/16.png)

14. Clique em **salvar**.

### Configurar pedidos

1. Em **gerenciar**, abra **Pedidos** e entre em **Fluxo de Pedidos**.
2. Defina o **Intermediador**.
3. Em **Pagamento do pedido**, escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos, com intermediador e pagamento](screenshots/7.png)

4. Clique em **salvar**.

### Configurar notificações

1. Em **gerenciar**, abra **Notificações**.
2. Em **Urls de notificações**, preencha só as URLs completas que o canal deve receber. Nenhuma é obrigatória: **URL para envio de produtos**, **URL de notificações do estoque**, **URL para envio dos preços**, **URL para envio de alteração na situação de pedidos**, **URL para envio do rastreio** e **URL para envio da nota fiscal**.

   ![Urls de notificações de produtos e estoque](screenshots/10.png)

3. Em **Notificações de Email**, marque **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue** se quiser esses envios.

   ![Opções de email de rastreamento e de entrega](screenshots/11.png)

4. Clique em **salvar**.

## Resultado
O Brinquedo Livre instalado aparece em **Minhas Integrações**, com o link **gerenciar**. Por esse link você revisa a conexão e mantém estoque, preços, pedidos e notificações do canal.

## Informações adicionais
- Em **Pedidos**, o Brinquedo Livre mostra **Fluxo de Pedidos**.
- A configuração é feita pela tela. Não há importação por planilha nesta integração.
