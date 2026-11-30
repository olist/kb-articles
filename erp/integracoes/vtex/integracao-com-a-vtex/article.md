# Integração com a VTEX

## Pré-requisitos
- URL de acesso à loja VTEX, com o protocolo https://
- Nome da conta na VTEX
- APPKEY e APPTOKEN gerados na VTEX

## Importante
- APPKEY e APPTOKEN não são criados nesta tela. No texto de ajuda de **APPKEY**, o link **clique aqui** abre o tutorial da VTEX para gerar as credenciais.
- O link **Acesse a ajuda sobre a integração** abre a ajuda do ERP sobre integrar com a VTEX.
- A URL da loja precisa do endereço com protocolo, como https://www.minhalojavirtual.com.br.

## Instruções
### Pela tela

1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração**.
3. Localize o canal **VTEX**, identificado como **Plataforma de e-commerce**, e clique em **instalar**.

   ![Catálogo de adicionar integração com o card VTEX](screenshots/2.png)

4. Na tela **Integração com VTEX**, seção **Conectar Integração**, confira o nome sugerido **VTEX**.

   ![Tela de conectar integração com o nome sugerido e os demais campos vazios](screenshots/3.png)

5. Preencha os campos. Nenhum deles é obrigatório nesta tela:
 - **Nome da integração no ERP**: nome da integração no ERP
 - **URL da loja**: endereço com protocolo, como https://www.minhalojavirtual.com.br
 - **Nome da conta**: nome da conta na VTEX
 - **APPKEY**: credencial gerada na VTEX
 - **APPTOKEN**: credencial gerada na VTEX, junto com a APPKEY

   ![Formulário de conexão preenchido](screenshots/4.png)

6. Se ainda não tiver as credenciais, clique em **clique aqui**, no texto de ajuda de **APPKEY**, para abrir o tutorial da VTEX.
7. Clique em **conectar com VTEX** para confirmar a conexão.

### Em uma integração já adicionada

1. Acesse **Início > Integrações**.
2. Em **Minhas Integrações**, localize o card **VTEX**. Em **Pesquise pelo nome da integração**, digite o nome para filtrar a lista.

   ![Lista de integrações filtrada por VTEX](screenshots/1.png)

3. Clique em **gerenciar**.
4. Confira a tela **Conectar Integração**. A **URL da loja** já vem preenchida. **Nome da conta**, **APPKEY** e **APPTOKEN** aparecem ocultos. A seção **Autenticação** e o botão **conectar com VTEX** continuam na tela. **gerenciar** não abre abas **Produtos**, **Pedidos**, **Mapeamentos** ou **Outros**.

   ![Conexão reaberta em um card VTEX não conectado](screenshots/5.png)

   ![Conexão reaberta em um card VTEX inativo](screenshots/7.png)

5. Para confirmar a conexão de novo, clique em **conectar com VTEX**.

## Resultado
Antes de confirmar, a tela mostra o título **Integração com VTEX**, o subtítulo **Conectar Integração** e o botão **conectar com VTEX**. Uma integração já adicionada aparece em **Minhas Integrações** como **Plataforma de e-commerce**, com o status visível no card.

## Informações adicionais
### O menu do card reúne outras ações

No menu de reticências do card não conectado, você encontra **Excluir todos os anúncios no ERP** e **Excluir integração**.

![Menu do card VTEX não conectado](screenshots/6.png)

No card inativo, o mesmo menu inclui também **Ativar integração**.

![Menu do card VTEX inativo](screenshots/8.png)

**Excluir todos os anúncios no ERP** só fica disponível quando essa opção foi liberada para a empresa. Se ela não aparecer, peça acesso ao administrador da conta.
