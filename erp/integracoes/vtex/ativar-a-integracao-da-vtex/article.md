# Ativar a integração da VTEX

A integração com a VTEX autentica a loja virtual no ERP da Olist com a URL da loja, o nome da conta e as credenciais APPKEY e APPTOKEN. Com ela, você deixa a conexão pronta para autenticar a loja.

Você instala o canal, classificado como plataforma de ecommerce, em **Início > Integrações**, ou reabre a mesma tela de conexão em uma integração VTEX já adicionada. Na tela, também dá para consultar a ajuda da VTEX para gerar as credenciais e a ajuda do ERP sobre a integração.

## Pré-requisitos
- URL de acesso à loja VTEX, com o protocolo https://
- Nome da conta na VTEX
- APPKEY e APPTOKEN gerados na VTEX

## Instruções
### Pelo catálogo de integrações

1. Acesse **Início > Integrações**.
2. Clique em **Adicionar integração**.
3. Localize o canal **VTEX**, identificado como **Plataforma de e-commerce**, e clique em **instalar**.

   ![Catálogo de integrações com o card VTEX e o link instalar](screenshots/2.png)

4. Na tela **Integração com VTEX**, seção **Conectar Integração**, preencha os dados. Nenhum campo é obrigatório.
 - **Nome da integração no ERP**: ao instalar, vem preenchido com VTEX. Ajuste o nome se quiser.
 - **URL da loja**: informe o endereço de acesso com protocolo, como https://www.minhalojavirtual.com.br.
 - **Nome da conta**: informe o nome da conta na VTEX.
 - **APPKEY**: credencial gerada na VTEX.
 - **APPTOKEN**: credencial gerada na VTEX, junto com a APPKEY.

   ![Tela Conectar Integração com os campos e o botão conectar com VTEX](screenshots/3.png)

   ![Formulário de conexão preenchido só com dados fictícios, sem acionar conectar co](screenshots/4.png)

5. Se ainda não tiver as credenciais, acesse o link **clique aqui**, no texto de ajuda de **APPKEY**, para abrir o tutorial da VTEX.
6. Para ver a ajuda do ERP sobre integrar com a VTEX, acesse o link **Acesse a ajuda sobre a integração**.
7. Clique em **conectar com VTEX** para autenticar a loja no ERP.

### Em uma integração já adicionada

1. Acesse **Início > Integrações**.
2. Em **Minhas Integrações**, localize o card VTEX. Use **Pesquise pelo nome da integração** para filtrar a lista pelo nome.

   ![Lista Minhas Integrações filtrada por VTEX, com status e link gerenciar](screenshots/1.png)

3. Clique em **gerenciar**.
4. Na tela **Conectar Integração**, confira a **URL da loja**, já preenchida, e os campos **Nome da conta**, **APPKEY** e **APPTOKEN**, que aparecem mascarados. A seção **Autenticação** continua na tela.

   ![Conectar Integração reaberta pelo gerenciar, com URL preenchida e credenciais mascaradas](screenshots/5.png)

   ![gerenciar do card VTEX inativo também mostra só Conectar Integração, com credenc](screenshots/7.png)

5. Clique em **conectar com VTEX** para autenticar a loja no ERP.

## Informações adicionais
- A integração já adicionada aparece em **Minhas Integrações** como **Plataforma de e-commerce**, com o status visível no card.
- No card com status **INATIVA**, o menu de reticências também mostra **Ativar integração**.
