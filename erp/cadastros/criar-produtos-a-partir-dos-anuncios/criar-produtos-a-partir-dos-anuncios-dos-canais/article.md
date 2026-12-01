# Criar produtos a partir dos anúncios dos canais

Em **Cadastros > Produtos**, **receber do e-commerce** traz anúncios de uma loja conectada para o cadastro do ERP da Olist. Você cria produtos novos e pode atualizar dados, preço, estoque, imagens e dados fiscais dos produtos que já existem.

No painel, escolha a integração, defina se recebe todos os anúncios, só os novos ou um anúncio individual, ajuste as opções e importe.

## Pré-requisitos
- Uma integração de ecommerce já conectada, para selecionar no painel.
- Se **receber do e-commerce** não aparecer, peça acesso ao administrador da conta.

## Importante
- O painel mostra **Consumo de anúncios** e **Anúncios restantes**. Confira esses valores antes de importar.
- Ao marcar **Atualizar preço dos produtos já existentes**, o preço de cadastro passa a seguir o preço do anúncio da plataforma.
- **Unidade**, **NCM** e **Origem** valem para produtos novos e para produtos atualizados que ainda não têm dados fiscais. Se os produtos tiverem dados fiscais diferentes, deixe esses campos vazios e complete depois na tela de produtos.
- As variações do ecommerce precisam ter os mesmos nomes no ERP. Nomes diferentes podem duplicar as variações.

## Instruções
1. Acesse **Cadastros > Produtos**.
2. Na listagem, clique em **receber do e-commerce**.

   ![Listagem de produtos com o botão receber do e-commerce](screenshots/1.png)

3. Escolha a integração conectada e clique em **Avançar**.

   ![Painel Receber produtos do e-commerce com consumo de anúncios e integração](screenshots/2.png)

4. Em **O que você deseja receber?**, escolha **Todos os anúncios**, **Apenas anúncios novos** ou **Anúncio individual**. Se escolher **Anúncio individual**, preencha **Identificador do anúncio**.

   ![Opções de O que você deseja receber?](screenshots/3.png)

   ![Anúncio individual com o campo Identificador do anúncio](screenshots/4.png)

5. Em **Opções de atualização**, marque **Atualizar dados do produto** se os dados do produto já existente devem ser atualizados. Escolha **Todos os dados** ou **Apenas dados não preenchidos**. O ícone ao lado abre **Dados importados do anúncio**.

   ![Lista Dados importados do anúncio](screenshots/7.png)

6. Marque **Atualizar preço dos produtos já existentes** se o preço de cadastro deve passar a ser o preço do anúncio.

   ![Atualizar preço dos produtos já existentes com o aviso do preço de cadastro](screenshots/10.png)

7. Marque **Atualizar o estoque** e escolha o **Depósito** que receberá o estoque. Marque **Atualizar imagens** se as imagens do anúncio também devem ser trazidas.

   ![Atualizar o estoque com o campo Depósito](screenshots/9.png)

8. Marque **Preencher dados fiscais (NCM, Origem, Unidade)** e informe **Unidade**, **NCM** e **Origem** quando quiser usar esses dados na importação. O ícone ao lado orienta a deixar os campos vazios quando os dados fiscais forem diferentes.

   ![Painel com identificador e dados fiscais preenchidos](screenshots/5.png)

   ![Aviso para completar os dados fiscais depois na tela de produtos](screenshots/8.png)

9. Abra **Importação de variações** e confira o aviso. Ele aponta para **Configurações de Variações de Produtos**.

   ![Aviso Importação de variações](screenshots/6.png)

10. Clique em **Importar**.

   ![Painel preenchido com o botão Importar](screenshots/11.png)

## Informações adicionais
- **Todos os dados** substitui os dados do produto já existente pelos dados do anúncio. **Apenas dados não preenchidos** completa só o que ainda está vazio.
- O ícone de **Atualizar dados do produto** lista os dados importados do anúncio.
