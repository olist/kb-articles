# Como integrar e usar Hipervinho

No ERP da Olist, a integração com o Hipervinho liga o canal ao ERP para você definir como estoque, preços, produtos e pedidos circulam entre os dois.

A instalação começa em **Adicionar integração**. O uso fica no card do Hipervinho, em **gerenciar**, nas abas **Conexão**, **Produtos**, **Pedidos** e **Notificações**.

## Pré-requisitos
- O Hipervinho precisa aparecer em **Adicionar integração** ou já estar em **Minhas Integrações**.
- As naturezas de operação usadas em **Pedidos** precisam já estar cadastradas no ERP. Os campos só listam o que já existe.

## Importante
- Em **Conexão**, o identificador do integrador e o token ficam só para consulta e cópia. Não compartilhe esses valores.
- Em **Lançamento de estoque para saídas**, a reserva está habilitada. O lançamento automático ao salvar não é recomendado.
- Com **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)**, a divergência fica como pagamento não integrado.

## Instruções
#### Instalar o Hipervinho

1. Acesse **Início > Integrações**.

   ![Lista Minhas Integrações, com Adicionar integração e cards](screenshots/1.png)

2. Clique em **Adicionar integração** e localize **Hipervinho**.
3. Clique em **instalar**.
4. Em **Minhas Integrações**, clique em **gerenciar** no card do Hipervinho.

#### Conferir a conexão

1. Abra a aba **Conexão**.
2. Confira o nome, o identificador do integrador e o token. Copie o token somente se precisar usá-lo fora desta tela.

   ![Aba Conexão do Hipervinho, com nome, identificador e token](screenshots/3.png)

#### Configurar produtos

1. Abra a aba **Produtos** e entre em **Regras de Estoque**.
2. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.

   ![Regras de estoque, com atualização, depósitos e lançamento de saídas](screenshots/4.png)

3. Quando houver tabela de depósitos, defina a regra em cada linha.
4. Em **Lançamento de estoque para saídas**, escolha **Usar configuração padrão da conta**, **Manual**, **Automático ao autorizar NF**, **ao salvar NF**, **ao salvar pedido** ou **ao marcar enviado**.
5. Marque ou desmarque **Utilizar estoque de segurança**.
6. Em **Preços**, escolha **Preço fixo**, **Conforme lista de preços** ou **Conforme regras de preço**.
7. Informe **Percentual**, com vírgula decimal, e **Adicional de frete**, em reais. Escolha **Base simples** ou **Base por dentro**.

   ![Preços, com percentual, adicional de frete e base de cálculo](screenshots/5.png)

8. Para usar regras, clique em **adicionar regra de preço e pesos**. Informe valor fixo, com limite, adicional e valor máximo, ou faixa de peso, com de, até e frete.

   ![Formulário de regra de preço e pesos](screenshots/6.png)

9. Em **Fluxo de Produtos**, marque ou desmarque **Enviar dias para preparação ao sincronizar**.
10. Clique em **salvar**.

#### Configurar pedidos

1. Abra a aba **Pedidos** e entre em **Fluxo de Pedidos**.
2. Defina o **Intermediador**.
3. Escolha **Utilizar valor de pagamento integrado enviado pelo canal (Recomendado)** ou **Considerar pagamento como Não integrado**.

   ![Fluxo de pedidos, com intermediador e pagamento](screenshots/7.png)

4. Em **Dados Fiscais**, escolha **Natureza de operação para venda**.

   ![Dados fiscais, com natureza de operação para venda](screenshots/8.png)

5. Para usar outra natureza quando o destinatário for contribuinte, marque **Definir natureza de operação diferente para destinatários contribuintes do ICMS**.
6. Escolha **Natureza de operação de venda para destinatários contribuintes do ICMS**. O ERP identifica o contribuinte e aplica a natureza selecionada.

   ![Natureza diferente para contribuinte de ICMS](screenshots/9.png)

7. Clique em **salvar**.

#### Configurar notificações

1. Abra a aba **Notificações**.
2. Em **Urls de notificações**, preencha só as URLs completas que o canal deve receber. Nenhuma é obrigatória:
 - **URL para envio de produtos**
 - **URL de notificações do estoque**
 - **URL para envio dos preços**
 - **URL para envio de alteração na situação de pedidos**
 - **URL para envio do rastreio**
 - **URL para envio da nota fiscal**

   ![Urls de notificações](screenshots/10.png)

3. Em **Notificações de Email**, marque ou desmarque **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado** e **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**.

   ![Notificações de email de rastreamento e de entrega](screenshots/11.png)

4. Clique em **salvar**.

## Resultado
O Hipervinho instalado aparece em **Minhas Integrações**, com o link **gerenciar**. Em **gerenciar**, ficam as abas **Conexão**, **Produtos**, **Pedidos** e **Notificações**.
