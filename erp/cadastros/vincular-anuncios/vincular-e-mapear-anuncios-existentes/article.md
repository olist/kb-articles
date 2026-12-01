# Vincular e mapear anúncios existentes

Na aba **Anúncios** do produto, no ERP da Olist, você associa ao cadastro um anúncio que já está publicado em um ecommerce. Você escolhe a integração e informa o identificador.

Ao enviar o produto ao ecommerce, um anúncio é criado automaticamente. O vínculo manual serve para produtos já publicados ou para vários anúncios do mesmo produto. Pela listagem, você também inicia o recebimento de anúncios de uma integração já conectada.

## Pré-requisitos
- A aba **Anúncios** fica disponível quando a conta tem plataforma de ecommerce, API de web services ou lista de atualizações.
- Para o vínculo manual, tenha uma integração no seletor **E-commerce** e saiba o identificador do anúncio já publicado.
- Para receber anúncios pela listagem, tenha uma integração selecionável em **Receber produtos do e-commerce**.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Importante
- Na visualização do produto, sem **Editar**, a aba **Anúncios** não mostra **Adicionar anúncio**. Inclua um produto ou clique em **Editar**.
- Se **Descrição** ou **Descrição complementar** ficarem em branco, a tela usa o texto correspondente do cadastro do produto.
- **editar preços** não abre a edição de preços enquanto o produto não foi salvo. A confirmação pede para salvar o produto antes.

## Instruções
### Ao incluir um produto

1. Acesse **Cadastros > Produtos**.

   ![Listagem de produtos](screenshots/1.png)

2. Clique em **Incluir produto**.
3. Abra a aba **Anúncios**.

   ![Aba Anúncios no produto em inclusão](screenshots/2.png)

4. Clique em **Adicionar anúncio**.

   ![Painel Anúncio antes do preenchimento](screenshots/3.png)

5. Selecione o **E-commerce** e informe o **Identificador**. Preencha **Descrição** e **Descrição complementar** somente se quiser um texto diferente do cadastro.

   ![Painel Anúncio preenchido no produto em inclusão](screenshots/4.png)

6. Se for editar preços com o produto ainda não salvo, clique em **editar preços** e confirme em **salvar produto e editar preços**. Para voltar, clique em **Cancelar ESC**.

   ![Confirmação para salvar o produto antes de editar preços](screenshots/5.png)

7. Clique em **Aplicar** para registrar o vínculo no formulário do produto e em **Salvar** para gravar o produto. O anúncio informado fica associado ao produto em inclusão.

### Ao editar um produto

1. Acesse **Cadastros > Produtos** e clique em um produto da lista.
2. Abra a aba **Anúncios** para consultar os vínculos já gravados, nas colunas **E-commerce** e **Identificador**.

   ![Aba Anúncios na visualização do produto](screenshots/11.png)

3. Clique em **Editar**.

   ![Aba Anúncios depois de Editar](screenshots/12.png)

4. Clique em **Adicionar anúncio**.

   ![Painel Anúncio vazio no produto em edição](screenshots/13.png)

5. Selecione o **E-commerce**, informe o **Identificador** e, se quiser, preencha **Descrição** e **Descrição complementar**.

   ![Painel Anúncio preenchido no produto em edição](screenshots/14.png)

6. Clique em **Aplicar** para registrar o vínculo no formulário e em **Salvar** para gravar o produto. Enquanto o painel não for aplicado, a tabela continua exibindo os anúncios anteriores.

### Receber produtos do e-commerce

1. Em **Cadastros > Produtos**, clique em **receber do e-commerce**. Ou abra **Mais ações** e clique em **Receber produtos do e-commerce**.

   ![Menu Mais ações da listagem de produtos](screenshots/6.png)

2. Confira **Consumo de anúncios** e **Anúncios restantes**, selecione a **Integração** e preencha **Produtos**.

   ![Popup Receber produtos do e-commerce](screenshots/7.png)

3. Clique em **Avançar**. Ao continuar, você é direcionado para a nova tela de anúncios. Para sair sem continuar, clique em **Fechar**.

## Informações adicionais
### Vários anúncios no mesmo produto

A aba **Anúncios** permite adicionar mais de um anúncio para o mesmo produto.

### Situação na tabela de vínculos

Uma linha da tabela pode exibir uma situação, como **Rejeitado**, e o link **ver anúncio**.

### Notificação de estoque fica nas configurações da aba

Em **Configurações avançadas** da aba **Anúncios**, **Notificação de estoque** oferece **Sim** ou **Não** e inclui o produto na lista de atualizações. Essa opção não fica no painel do vínculo.

### Planilha de produtos não mapeia anúncio

**Importar produtos de uma planilha**, em **Mais ações**, não apresenta colunas de anúncio, ecommerce ou mapeamento.
