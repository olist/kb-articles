# Como integrar e usar Loggi

## Pré-requisitos
- Tenha o **Integration Code** fornecido pela Loggi.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Nenhum campo desta tela é marcado como obrigatório.
- O formulário da Loggi não tem bloco de webhook.
- Se **Habilitar atualização automática de rastreios** não aparecer, peça ao administrador da conta.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Formas de envio**, no grupo **Expedição e Logística**.
2. Clique em **Incluir forma de envio**.
3. Em **Tipo logística**, selecione **Loggi**.
4. Preencha **Descrição da forma de envio**.
5. Em **Imprimir automaticamente ao finalizar embalagem**, escolha **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
6. Em **Imprimir automaticamente ao finalizar expedição**, escolha **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
7. Em **Configurações da Loggi**, preencha **Integration Code**.
8. Em **Habilitar atualização automática de rastreios**, escolha **Não** ou **Sim**.
9. Em **Layout de impressão da etiqueta**, escolha **A4** ou **A6**.
10. Em **Tipo de serviço**, escolha **Coleta Pulverizada**, **Drop Off** ou **Coleta Fixa Recorrente**.
11. Se quiser marcar os pedidos de frete como isentos de ICMS, habilite **Isenção de ICMS nos pedidos de frete**.

   ![Formulário da Loggi com Integration Code, layout da etiqueta e tipo de serviço](screenshots/3.png)

12. Em **Gateway logístico**, selecione um gateway já configurado na conta ou deixe **Não possui**.
13. Clique em **Salvar**. A forma de envio fica configurada com o Integration Code, o layout da etiqueta e o tipo de serviço.

## Resultado
A forma de envio aparece na lista **Formas de envio**, com a descrição, o tipo de logística e o gateway.
