# Configurar o balanço de estoque usado pela API

Em **Configurações de API**, você define como o ERP da Olist trata o balanço de estoque gerado pela API. Dá para escolher se um novo registro é criado quando preço e quantidade permanecem iguais aos da última atualização e se o estoque dos anúncios é sincronizado nesse momento.

## Importante
Se a opção não aparecer para você, peça acesso ao administrador da conta.

## Como acessar
Acesse **Configurações > Configurações ERP**. Na página **Configurações do Sistema ERP**, aba **Geral**, clique em **Configurações de API**.

![Aba Geral com o link Configurações de API](screenshots/16.png)

## Estoque API
O grupo **Estoque API** reúne as opções do balanço de estoque usado pela API.

![Opções de Estoque API](screenshots/20.png)

- **Forçar criação de novo registro de balanço de estoque quando preço e quantidade são iguais a da última atualização**: opção somente para registros de balanço de estoque.
- **Sincronizar estoque de anúncios automaticamente ao gerar balanço via API**: se desabilitada, o estoque dos anúncios não é atualizado ao criar um balanço de estoque pela API.
