# Como integrar e usar Posta Já

No ERP da Olist, a forma de envio da Posta Já reúne o token de acesso, a impressão automática e as regras de rastreio e de declaração de conteúdo. Com ela, você cota o frete do parceiro, imprime a etiqueta ao finalizar a embalagem ou a expedição e, com o rastreio automático, obtém o endereço de webhook para informar no painel da Posta Já.

O cadastro fica em **Configurações > Configurações ERP > Vendas > Formas de envio**, no grupo **Expedição e Logística**.

## Pré-requisitos
- Tenha o token da Posta Já, que é a chave de acesso à API.
- Para a atualização automática de rastreios, tenha acesso ao painel da Posta Já, onde o endereço de webhook deve ser informado.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Nenhum campo do cadastro é obrigatório.
- O **Endereço do webhook** só aparece com **Habilitar atualização automática de rastreios** em **Sim** e só fica disponível depois de salvar.
- **Utiliza declaração de conteúdo** em **Sim** possibilita concluir expedições sem notas fiscais.

## Instruções
1. Acesse **Configurações > Configurações ERP > Vendas > Formas de envio**, no grupo **Expedição e Logística**.
2. Clique em **Incluir forma de envio**.
3. Em **Tipo logística**, selecione **Posta Ja**.
4. Preencha **Descrição da forma de envio**.
5. Em **Imprimir automaticamente ao finalizar embalagem**, escolha **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
6. Em **Imprimir automaticamente ao finalizar expedição**, escolha **Não imprimir**, **DANFE** ou **Etiqueta de envio**.
7. Em **Configurações de autenticação**, preencha **Token** com a chave de acesso à API e clique em **Testar credenciais**.

   ![Formulário da Posta Já com o token preenchido](screenshots/5.png)

8. Em **Configurações da Posta Já**, defina **Habilitar atualização automática de rastreios**. Com **Sim**, o campo **Endereço do webhook** aparece, ainda vazio, com o botão **Copiar**.

   ![Rastreio automático da Posta Já e endereço do webhook](screenshots/9.png)

9. Defina **Utiliza declaração de conteúdo** como **Sim** ou **Não**.
10. Em **Gateway logístico**, selecione um gateway já configurado na conta ou deixe **Não possui**.
11. Clique em **Buscar formas de frete** para consultar as formas de frete do parceiro.
12. Clique em **Salvar**. A forma de envio é gravada e, com o rastreio automático em **Sim**, o **Endereço do webhook** fica disponível. Copie o endereço e informe-o no painel da Posta Já.

## Resultado
A forma de envio da Posta Já fica na lista **Formas de envio**, com a descrição, o tipo de logística e o gateway. Com o rastreio automático habilitado, o endereço de webhook para o painel do parceiro passa a estar disponível depois de salvar.

## Informações adicionais
- Na linha da forma cadastrada, o menu oferece **Desabilitar**, **Habilitar** e **Mapear formas de frete** com plataformas de ecommerce.
