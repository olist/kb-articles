# Publicar anúncios a partir do produto

## Pré-requisitos
- Uma loja ou marketplace já conectado. Os seletores listam somente destinos já disponíveis na conta.
- Para dados fiscais, uma integração compatível nesse seletor. A lista mostra integrações Shopee e Mercado Livre já conectadas.
- Para sugerir ao catálogo da Amazon, o botão **enviar ao catálogo da Amazon** na faixa da listagem.

## Importante
- Em **Enviar produtos para o e-commerce**, **Avançar** dispara o envio. Não há uma segunda confirmação.
- As configurações adicionais feitas na administração da loja são sobrescritas pelas configurações atuais do ERP.
- **Sincronizar anúncios** só aparece em **Mais ações**, depois de marcar produtos. Não aparece no menu **•••** da linha.
- As plataformas mudam conforme a ação e são as integrações já conectadas na conta.

## Instruções
### Enviar pela linha do produto

1. Acesse **Cadastros > Produtos**.
2. Localize o produto pela pesquisa de nome, código (SKU) ou GTIN/EAN, ou pelos filtros **Todos**, **Simples**, **Kits**, **Variações**, **Fabricado** e **Matéria-prima**.
3. Na linha do produto, abra o menu **•••** e clique em **Enviar para o e-commerce**.
4. Em **Plataforma**, troque **Selecione** pela loja ou marketplace desejado.
5. Revise as opções, que já vêm marcadas: **Atualizar estoque no e-commerce** e **Parar o envio em lote caso algum produto seja rejeitado**. As duas são opcionais.
6. Se quiser, abra **O que será enviado para o e-commerce?**. O aviso informa a sobrescrita das configurações da loja. **Voltar** retorna ao painel. A tela não lista os campos enviados.
7. Clique em **Avançar** para enviar. Aparece **Enviando produto...** e, em seguida, **Um anúncio foi enviado com sucesso** para a plataforma escolhida. O painel fecha e a listagem recarrega.

### Enviar em lote

1. Em **Cadastros > Produtos**, marque a caixa de um ou mais produtos.

   ![Mais ações sem seleção, sem ação de publicar anúncio; contém receber, imprimir, ](screenshots/14.png)
2. A barra inferior mostra a quantidade selecionada e os botões **Enviar para o e-commerce**, **editar dados em massa** e **Mais ações**.

   ![Barra de seleção com o botão Enviar para o e-commerce](screenshots/30.png)

3. Clique em **Enviar para o e-commerce** na barra, ou abra **Mais ações** e clique em **Enviar para o e-commerce**.
4. No painel **Enviar produtos para o e-commerce**, **Plataforma** inicia em **Selecione**. As opções **Atualizar estoque no e-commerce** e **Parar o envio em lote caso algum produto seja rejeitado** já vêm marcadas. **Fechar** sai do painel.

   ![Painel Enviar produtos para o e-commerce com as opções de estoque e de interrupção do lote](screenshots/31.png)

5. Escolha a plataforma e clique em **Avançar** para enviar os produtos marcados.

### Enviar preços

1. Em **Cadastros > Produtos**, abra o **•••** da linha do produto, ou marque produtos e abra **Mais ações**.
2. Clique em **Enviar preços para o e-commerce**.
3. No painel **Enviar preços para o e-commerce**, use **Selecione um ou mais e-commerces**. Há **Selecionar todos** e os grupos **Plataforma de e-commerce**, **Marketplace**, **Hub** e **Outra Integração**, com o texto **Sincronização de preços**.

   ![Painel Enviar preços para o e-commerce com os grupos de integração](screenshots/22.png)

4. Marque um ou mais destinos.

   ![Painel de preços com Ecommerce da Olist marcado](screenshots/23.png)

5. Clique em **selecionar** para enviar os preços aos e-commerces marcados, ou em **cancelar** para sair sem enviar.

### Enviar estoque

1. Em **Cadastros > Produtos**, abra o **•••** da linha ou, com produtos marcados, **Mais ações**.
2. Clique em **Enviar estoque ao e-commerce**. O painel abre com o título **Enviar estoque para o e-commerce**.
3. Leia **Sincronização de estoque** e selecione as plataformas que devem receber o estoque.

   ![Painel Enviar estoque para o e-commerce com Enviar saldo físico selecionado](screenshots/24.png)

4. Escolha **Enviar saldo físico**, já selecionado, ou **Enviar saldo disponível**.

   ![Painel de estoque com Ecommerce da Olist marcado](screenshots/25.png)

5. Clique em **selecionar** para enviar o saldo escolhido às plataformas marcadas, ou em **Cancelar** para sair sem enviar.

### Enviar dados fiscais

1. Em **Cadastros > Produtos**, abra o **•••** da linha ou, com produtos marcados, **Mais ações**.
2. Clique em **Enviar dados fiscais para o e-commerce**.
3. No painel de mesmo nome, em **Integração**, escolha o destino. A opção inicial é **Shopee**. A lista mostra integrações Shopee e Mercado Livre já conectadas.

   ![Painel Enviar dados fiscais para o e-commerce com Integração em Shopee](screenshots/26.png)

4. Clique em **selecionar** para enviar os dados fiscais à integração escolhida. O painel também pode ser fechado sem enviar.

### Sincronizar anúncios

1. Em **Cadastros > Produtos**, marque um ou mais produtos.
2. Abra **Mais ações**.

   ![Mais ações da seleção com Enviar para o e-commerce, envio de preços, estoque e dados fiscais, e Sincronizar anúncios](screenshots/27.png)

3. Clique em **Sincronizar anúncios**.
4. No painel **Sincronizar anúncios**, **Plataforma** inicia em **Tray**. O texto **Sincronização de anúncios** explica que o procedimento valida os anúncios existentes dos produtos selecionados com o e-commerce selecionado. Se ainda não existir anúncio, ele é criado quando houver correspondência de código ou descrição.

   ![Painel Sincronizar anúncios com Plataforma em Tray](screenshots/28.png)

5. Clique em **sincronizar** para validar os anúncios na plataforma e criar anúncio quando código ou descrição corresponder, ou em **fechar** para sair sem sincronizar.

### Sugerir produtos ao catálogo da Amazon

1. Em **Cadastros > Produtos**, na faixa **Aumente suas vendas**, clique em **enviar ao catálogo da Amazon**.
2. A tela passa para **Anúncios** com a integração Amazon ERP e abre o painel **Enviar produtos para o catálogo da Amazon**.
3. Use as abas **todos**, **ativos**, **rejeitados**, **em processamento**, **não aprovados** e **não publicados**, a pesquisa por nome ou GTIN e as colunas **Produto**, **GTIN** e **Preço**. A tela mostra o consumo de sugestões do catálogo, com quantidade usada, limite e restantes.

   ![Painel Enviar produtos para o catálogo da Amazon com abas e contador de consumo](screenshots/15.png)

4. Marque os produtos desejados.

   ![Catálogo da Amazon com um produto marcado](screenshots/16.png)

5. Clique em **enviar produtos** para sugerir os produtos marcados ao catálogo da Amazon. **cancelar** fecha o painel e permanece em **Anúncios**. Para voltar aos produtos, use o menu **Produtos**.

## Resultado
Depois de **Avançar** no envio de um produto, a mensagem **Um anúncio foi enviado com sucesso** substitui **Enviando produto...**. O painel fecha e a listagem de produtos recarrega.

## Informações adicionais
- A listagem mostra ícones de canal nos produtos já mapeados e, em alguns, o indicador **Mapeamento com erro**.
- **Parar o envio em lote caso algum produto seja rejeitado** interrompe o envio em lote quando algum produto é rejeitado.
