# API do ERP: Token API e aplicativos

O Token API é o identificador único da conta no ERP da Olist. Com ele, aplicações externas realizam operações nessa conta pelas APIs.

Em **Aplicativos**, você conecta o ERP a aplicações externas, define o que cada aplicativo pode acessar e gera chaves de acesso. Em **Configurações de API**, você consulta as opções de balanço de estoque feito pela API. Os três links ficam em **Configurações > Configurações ERP**, na aba **Geral** da página **Configurações do Sistema ERP**.

## Importante
- Compartilhar o Token com um serviço de terceiros dá a esse serviço acesso aos dados da conta no Sistema ERP por meio da API. Antes de compartilhar, consulte as políticas e os termos desse terceiro.
- O plano permite no máximo 05 aplicativos API. Com o limite atingido, a mensagem é: Você atingiu o limite de 05 aplicativos api do seu plano.
- Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Instruções
### Consultar o Token API

1. Acesse **Configurações > Configurações ERP**.
2. Na página **Configurações do Sistema ERP**, permaneça na aba **Geral**.

   ![Aba Geral com os links Aplicativos, Token API e Configurações de API](screenshots/16.png)

3. Clique em **Token API**. A tela mostra o campo **Token**, o texto de ajuda, o aviso de atenção e os botões **gerar token API** e **remover token API**.

   ![Tela Token API com o campo Token, o aviso e os botões gerar token API e remover token API](screenshots/17.png)

### Cadastrar um aplicativo

1. Acesse **Configurações > Configurações ERP**.
2. Na aba **Geral**, clique em **Aplicativos**. A página explica que os aplicativos conectam o Sistema ERP a aplicações externas via API e que, ao cadastrar um aplicativo, você gerencia permissões e gera chaves de acesso.

   ![Lista de aplicativos com o botão + novo aplicativo e a data Criado em](screenshots/21.png)

3. Clique em **+ novo aplicativo**. Se o plano já tiver 05 aplicativos, o painel **Novo Aplicativo API** mostra **05/05 Aplicativos criados** e a mensagem de limite, sem formulário. Clique em **fechar** para sair do painel.

### Revisar um aplicativo existente

1. Em **Aplicativos**, clique em **detalhes** no aplicativo desejado.
2. Confira **Nome do aplicativo**, **URL de Redirecionamento** e **Client ID**. A chave fica em um campo de senha, com os botões **exibir** e **gerar novas chaves**.

   ![Identificação do aplicativo, Client ID, chave e início da tabela de permissões](screenshots/18.png)

3. Na tabela de permissões, clique em **Marcar todos** ou marque as caixas de cada módulo. As colunas são **Acesso ao módulo**, **Leitura**, **Incluir e editar** e **Excluir**. Alguns módulos não oferecem todas essas ações. No fim da tela estão **salvar** e **cancelar**.

   ![Fim da tabela de permissões, com salvar e cancelar](screenshots/19.png)

### Consultar as configurações de estoque da API

1. Na aba **Geral** de **Configurações do Sistema ERP**, clique em **Configurações de API**.
2. Leia as duas opções de **Estoque API** e os textos de ajuda:
 - **Forçar criação de novo registro de balanço de estoque quando preço e quantidade são iguais a da última atualização**: opção somente para registros de balanço de estoque.
 - **Sincronizar estoque de anúncios automaticamente ao gerar balanço via API**: se estiver desabilitada, o estoque dos anúncios não é atualizado ao criar um balanço de estoque pela API.

   ![Configurações de API com as duas opções de Estoque API](screenshots/20.png)

## Resultado
Na tela **Token API**, o campo **Token** aparece preenchido, com o texto de ajuda e o aviso de atenção. Em **Aplicativos**, a lista mostra cada aplicativo com **Criado em** e **detalhes**. Em **Configurações de API**, as duas opções de balanço de estoque aparecem com os textos de ajuda.

## Informações adicionais
- A lista de **Aplicativos** mostra a data de criação de cada aplicativo e o botão **detalhes**.
- No detalhe de um aplicativo já criado, você revisa nome, URL de redirecionamento, **Client ID**, chave e permissões por módulo, no estado anterior a salvar, gerar novas chaves ou excluir.
