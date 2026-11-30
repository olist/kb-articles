# Permitir que um usuário receba ou pague contas sem poder editá-las

No ERP da Olist, você define no perfil quem pode receber ou pagar contas sem editar o cadastro. No grupo **Finanças**, **Pode receber contas** e **Pode pagar contas** liberam essas ações mesmo com **Pode editar** desmarcado.

Use essa configuração quando a pessoa deve receber ou pagar contas e não deve editar o cadastro.

## Importante
- Para receber contas, o perfil precisa de **Pode editar** em **Contas a Receber** ou de **Pode receber contas** ligado. Para pagar, precisa de **Pode editar** em **Contas a Pagar** ou de **Pode pagar contas** ligado.
- **Pode receber contas** e **Pode pagar contas** não são ligados junto com **Pode editar**.
- Emitir cobrança e as ações da Conta Digital da Olist continuam exigindo **Pode editar**.

## Instruções
1. Acesse **Configurações > Configurações ERP > Geral > Cadastro de usuários do sistema**.
2. Edite o perfil.
3. Selecione o grupo **Finanças**.
4. Marque **Contas a Receber** para exibir **Pode receber contas** em **Outras permissões de ações**.
5. Marque **Contas a Pagar** para exibir **Pode pagar contas** em **Outras permissões de ações**.

   ![Contas a receber e contas a pagar marcadas, com Pode receber contas e Pode pagar contas desligados](screenshots/7.png)

6. Ligue **Pode receber contas** se o perfil deve receber contas sem editar o cadastro.

   ![Pode receber contas ligado em Outras permissões de ações](screenshots/9.png)

   ![Caixa marcado exibe só Pode incluir, Pode editar e Pode excluir. Abaixo continua](screenshots/8.png)

7. Ligue **Pode pagar contas** se o perfil deve pagar contas sem editar o cadastro.
8. Desmarque **Pode editar** só no módulo correspondente. Desmarcar **Pode editar** não desliga **Pode receber contas** nem **Pode pagar contas**.

   ![Pode receber contas e Pode pagar contas ligados, com Pode editar desmarcado](screenshots/10.png)

9. Clique em **salvar** para gravar o perfil.

## Informações adicionais
### Alcance das permissões

- **Pode receber contas** vale para receber contas (baixar a conta), uma a uma ou em lote, e para receber crediário no PDV da Olist.
- **Pode pagar contas** vale para pagar contas (baixar a conta), uma a uma ou em lote.
- As duas permissões também valem na API v3.
- **Pode incluir** e **Pode excluir** são independentes de **Pode receber contas** e de **Pode pagar contas**.
