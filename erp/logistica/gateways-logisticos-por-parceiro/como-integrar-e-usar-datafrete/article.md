# Como integrar e usar Datafrete

No ERP da Olist, a Datafrete entra como gateway logístico para cotar frete, imprimir etiqueta e acompanhar o rastreio. Você escolhe o tipo Datafrete, informa a URL da API e o token da sua conta e conclui o login na tela de inclusão.

## Pré-requisitos
- Conta na Datafrete, com a URL da API e o token.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Gateways logísticos**.

   ![Lista de Vendas com Gateways logísticos em Expedição e Logística](screenshots/6.png)

2. Clique em **Incluir gateway logístico**.
3. Em **Tipo**, selecione **Datafrete**.
4. Preencha **Descrição**, **URL da API** e **Token**. Esses campos não aparecem como obrigatórios. Se a autenticação indicar que você não está logado e que o token não foi informado, clique em **efetuar login**.
5. Em **Dimensões para cotação**, escolha **Utilizar as dimensões informadas na tela de cotação** ou **Utilizar as dimensões dos produtos**. O valor inicial é **Utilizar as dimensões informadas na tela de cotação**.
6. Clique em **Salvar**.
