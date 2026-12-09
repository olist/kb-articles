# Como integrar e usar Frenet

No ERP da Olist, você inclui a Frenet como gateway logístico para cotar frete, imprimir etiqueta e acompanhar o rastreio. Informe o token da sua conta e ajuste etiqueta, cotação e valor declarado.

O cadastro fica em **Configurações > Configurações ERP > Vendas > Expedição e Logística > Gateways logísticos**.

## Pré-requisitos
- Conta na Frenet, para informar o token.

## Importante
- Preencha o **Token** para conectar-se à Frenet.
- A tela também mostra **efetuar login**.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Gateways logísticos**.

   ![Lista de Expedição e Logística com Gateways logísticos](screenshots/6.png)

2. Clique em **Incluir gateway logístico**.
3. Em **Tipo**, selecione **Frenet**.
4. Preencha **Descrição** e **Token**.

   ![Formulário da Frenet com o token preenchido](screenshots/2.png)

5. Ajuste as opções da Frenet:
   - **Modelo da etiqueta para impressão**: escolha o modelo usado na impressão.
   - **Habilitar atualização automática de rastreios**: **Sim** ou **Não**. O valor inicial é **Não**.
   - **Dimensões para cotação**: **Utilizar as dimensões informadas na tela de cotação** ou **Utilizar as dimensões dos produtos**. O valor inicial é **Utilizar as dimensões informadas na tela de cotação**.
   - **Utilizar cotação simplificada**: **Não** ou **Sim**. O valor inicial é **Não**. Em **Sim**, a cotação usa URL exclusiva via ecommerce e retorna no máximo 2 cotações.
   - **Valor declarado dos produtos**: **Não enviar valor declarado** ou **Enviar soma dos valores dos produtos**. A opção de envio usa a soma dos preços dos produtos.
6. Clique em **Salvar**.
