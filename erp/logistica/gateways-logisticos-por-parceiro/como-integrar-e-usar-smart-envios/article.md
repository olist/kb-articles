# Como integrar e usar Smart Envios

Com o gateway logístico Smart Envios no ERP da Olist, você conecta a conta do parceiro para cotar frete, imprimir etiqueta e acompanhar o rastreio.

O cadastro fica em **Configurações > Configurações ERP > Vendas > Expedição e Logística > Gateways logísticos**.

## Pré-requisitos
- Conta no parceiro e o token de acesso da Smart Envios.

## Importante
- Em **Tipo**, a opção aparece como **SmartEnvios (beta)**.
- A tela avisa que a integração com este gateway logístico está em fase de testes.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Expedição e Logística > Gateways logísticos**.
2. Clique em **Incluir gateway logístico**.
3. Em **Tipo**, selecione **SmartEnvios (beta)**.
4. Preencha **Descrição** e **Token**. Nenhum dos campos aparece marcado como obrigatório. Se a autenticação informar que o token não foi informado, clique em **efetuar login**.

   ![Formulário SmartEnvios (beta) com aviso de fase de testes e token preenchido](screenshots/3.png)

5. Em **Modelo da etiqueta para impressão**, escolha o modelo da etiqueta.
6. Em **Tipo preferencial de cotação para criação do pedido**, escolha **Menor valor** ou **Menor tempo de entrega**. O valor inicial é **Menor valor**.
7. Em **Documento na impressão**, escolha **Etiqueta padrão** ou **Etiqueta com DANFE**.
8. Em **Habilitar atualização automática de rastreios**, escolha **Sim** ou **Não**. O valor inicial é **Não**.
9. Em **Dimensões para cotação**, escolha **Utilizar as dimensões informadas na tela de cotação** ou **Utilizar as dimensões dos produtos**. O valor inicial é **Utilizar as dimensões informadas na tela de cotação**.
10. Clique em **Salvar**.
