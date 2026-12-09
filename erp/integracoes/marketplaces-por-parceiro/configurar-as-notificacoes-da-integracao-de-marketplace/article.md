# Configurar as notificações da integração de marketplace

Na integração de marketplace do ERP da Olist, a aba **Notificações** define quais endereços o canal recebe e se o ERP envia email quando a situação do pedido muda. Você informa só as URLs que o canal deve receber e escolhe os emails de rastreamento e de entrega.

A configuração fica em **Início > Integrações**, no **gerenciar** do canal já instalado.

## Pré-requisitos
- A integração já precisa estar em **Minhas Integrações**.
- O conector precisa oferecer a aba **Notificações**.

## Importante
- A aba **Notificações** não aparece em todos os canais. Ela foi vista em Hipervinho e Brinquedo Livre e não no iFood Mercado.
- Nenhum campo de URL é obrigatório. Preencha só as URLs que o canal deve receber.

## Instruções
1. Acesse **Início > Integrações**.
2. Em **Minhas Integrações**, clique em **gerenciar** no card do canal.
3. Abra a aba **Notificações**.

#### Urls de notificações

4. Em **Urls de notificações**, preencha só as URLs que o canal deve receber. Use a URL completa.
 - **URL para envio de produtos**
 - **URL de notificações do estoque**
 - **URL para envio dos preços**
 - **URL para envio de alteração na situação de pedidos**
 - **URL para envio do rastreio**
 - **URL para envio da nota fiscal**

   ![Urls de notificações da integração](screenshots/10.png)

#### Notificações de Email

5. Em **Notificações de Email**, marque ou desmarque as opções que quiser usar.
 - **Enviar e-mail de rastreamento ao alterar a situação no ERP para enviado**
 - **Enviar e-mail de entrega ao alterar a situação no ERP para entregue**

   ![Opções de email de rastreamento e de entrega](screenshots/11.png)

6. Clique em **salvar**.
