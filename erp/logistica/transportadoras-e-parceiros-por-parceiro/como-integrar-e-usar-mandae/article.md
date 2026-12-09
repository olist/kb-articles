# Como integrar e usar Mandaê

No ERP da Olist, a forma de envio da Mandaê guarda as credenciais do parceiro e as regras de impressão, cotação e rastreio.

Você informa o token e o identificador, define a impressão da etiqueta e pode ligar a atualização automática dos rastreios para copiar o webhook e cadastrá-lo no painel da Mandaê.

## Pré-requisitos
- Tenha o **Token** e o **Identificador (Customer ID)** fornecidos pela Mandaê.
- Para a atualização automática de rastreios, tenha acesso ao painel da Mandaê, onde o webhook exibido pelo ERP deve ser informado.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Em **Tipo logística**, a opção aparece como **Mandaê (beta)**.
- Os campos do formulário não são obrigatórios.
- A **Configuração do Webhook** só aparece com **Habilitar atualização automática de rastreios** em **Sim**.
- Com **Utiliza declaração de conteúdo** em **Sim**, é possível concluir expedições sem notas fiscais.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Formas de envio**, no grupo **Expedição e Logística**.
2. Clique em **Incluir forma de envio**.
3. Em **Tipo logística**, selecione **Mandaê (beta)**.
4. Preencha **Descrição da forma de envio**.
5. Em **Imprimir automaticamente ao finalizar embalagem**, selecione **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
6. Em **Imprimir automaticamente ao finalizar expedição**, selecione **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
7. Em **Configurações de autenticação**, preencha **Token**, **Identificador (Customer ID)** e **Prefixo Rastreamento**. O **Token** é a chave de acesso à API da Mandaê. Se quiser, clique em **Testar credenciais**.

   ![Formulário da Mandaê com token, identificador e prefixo](screenshots/4.png)

8. Em **Habilitar atualização automática de rastreios**, selecione **Sim**.

   ![Configuração do webhook da Mandaê com URL, chave, valor e Copiar](screenshots/8.png)

9. Copie a **URL do Webhook** e o **Valor de autenticação** com **Copiar**. A **Chave de autenticação** vem preenchida com customerId. O valor é o **Identificador (Customer ID)** informado acima.
10. Informe a URL, a chave e o valor no painel da Mandaê.
11. Em **Utiliza declaração de conteúdo**, selecione **Sim** ou **Não**.
12. Informe **Transportador**.
13. Em **Modelo da etiqueta para impressão**, selecione **Etiqueta padrão** ou **Minha transportadora**.
14. Em **Código de barras da etiqueta**, selecione **Não imprimir**, **CEP de destino**, **Código de rastreio** ou **Número do pedido ou nota fiscal**.
15. Se quiser, defina **Agrupar produtos por embalagem**.
16. Em **Gateway logístico**, selecione um gateway já configurado na conta ou deixe **Não possui**.
17. Se quiser, clique em **Buscar formas de frete**.
18. Clique em **Salvar**. A forma de envio da Mandaê fica configurada com o token, o identificador e o prefixo de rastreamento.

## Resultado
A forma cadastrada aparece na lista **Formas de envio**, com a descrição, o tipo de logística e o gateway.
