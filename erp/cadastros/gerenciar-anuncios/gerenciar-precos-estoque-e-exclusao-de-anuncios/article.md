# Gerenciar preços, estoque e exclusão de anúncios

No ERP da Olist, você reajusta o preço dos anúncios em massa ou por planilha, envia preços e estoque ao ecommerce e exclui anúncios. Antes de gravar ou enviar, a tela pede confirmação.

O reajuste em massa fica em **Gerenciar preços dos anúncios**. O envio de estoque e a exclusão ficam na listagem do canal, em **Anúncios**. No gerenciador, você consulta os anúncios por forma de cálculo e vê as colunas **Título**, **SKU (produto)**, **Preço**, **Canal** e **Preço anunciado**.

## Pré-requisitos
- Ecommerce já conectado. O filtro e a exportação do gerenciador listam os canais conectados, e a listagem de **Anúncios** abre a partir do cartão do canal.
- Anúncios já existentes para reajustar, enviar ou excluir. A planilha só atualiza preços de anúncios que já existem.

## Importante
- Para alterar a forma de cálculo em massa, filtre um único ecommerce. Sem esse filtro, a tela avisa que é preciso escolher um ecommerce.
- A importação por planilha atualiza só preços de anúncios já existentes e passa esses anúncios para preço fixo ou lista de preço. O **Id** identifica o registro.
- **Enviar estoque** e **Excluir anúncios** não aparecem no gerenciador de preços nem em **Mais ações** de **Cadastros > Produtos**.
- **Remover preço promocional** aparece em **Mais ações** da seleção na aba **Todos**. Não aparece na seleção da aba **Preço fixo** com um ecommerce filtrado.

## Instruções
### Reajustar preços em massa

1. Acesse **Cadastros > Produtos > Mais ações > Gerenciar preços dos anúncios**.

   ![Mais ações de Produtos com Gerenciar preços dos anúncios](screenshots/35.png)

   ![Gerenciador de preços dos anúncios com abas e colunas de preço](screenshots/2.png)

2. Para alterar a forma de cálculo, filtre um ecommerce. Sem filtro, a tela avisa que é preciso escolher um ecommerce.

   ![Aviso para escolher um ecommerce antes de alterar a forma de cálculo](screenshots/7.png)

   ![Filtro de ecommerce aplicado no gerenciador](screenshots/9.png)

3. Use as abas **Todos**, **Igual ao produto**, **Preço fixo**, **Lista de preços**, **Regras do e-commerce**, **Calculadora** ou **Sugestão de preços** para achar os anúncios.
4. Marque os anúncios e abra **Mais ações** da seleção.
5. Escolha **Alterar preços**, **Alterar percentual adicional**, **Alterar forma de cálculo**, **Zerar acréscimo ou desconto** ou **Aplicar arredondamento**.

   ![Mais ações da seleção com reajuste e envio de preços](screenshots/10.png)

6. Em **Alterar preços**, defina o **Preço base**: **Calcular com base no preço do produto** ou **Apenas reajustar**.
7. Escolha o **Tipo**: **Aplicar descontos**, **Aplicar acréscimos** ou **Não reajustar**.
8. Informe percentuais ou valores de desconto, acréscimo e preço promocional, se for o caso. Use vírgula decimal, como na tela. Com o preço promocional ligado, a tela cria preço de/por. Desligado, remove esse preço.
9. Defina o **Arredondamento**: considerar centavos ou o último decimal, e substituir centavos por 99 ou por 00.

   ![Painel Alterar preços com percentuais e valores](screenshots/28.png)

10. Em **Alterar percentual adicional**, informe o percentual com vírgula decimal. A ajuda da tela informa que os anúncios passam a usar regra de preço personalizada. Dá para zerar o acréscimo ou desconto e ligar o arredondamento.

   ![Percentual adicional preenchido](screenshots/30.png)

   ![Arredondamento ligado no painel de percentual adicional](screenshots/31.png)

   ![Opção Zerar ligada no painel](screenshots/32.png)

11. Em **Alterar forma de cálculo**, escolha **Igual ao produto** ou **Preço fixo**. Com **Preço fixo**, o painel não traz campos extras.
12. Clique em **Alterar** para gravar a forma de cálculo. Nos outros painéis, confirme no botão final para gravar o reajuste. Feche o painel sem confirmar se não quiser gravar.

   ![Forma de cálculo com Preço fixo selecionado](screenshots/34.png)

### Atualizar preços por planilha

1. No gerenciador de preços, abra **Mais ações > Importar anúncios de uma planilha**.

   ![Mais ações do gerenciador com exportar e importar planilha](screenshots/3.png)

2. Confira as colunas **Id**, **Integração**, **Identificador**, **Título**, **Produto (SKU)**, **Preço de custo**, **Preço** e **Preço promocional**.
3. Clique em **Download do arquivo de layout** para baixar o modelo.
4. Leia os avisos: só preços de anúncios já existentes são atualizados, o **Id** identifica o registro e os anúncios importados passam a preço fixo ou lista de preço.
5. Selecione a planilha.
6. Clique em **Prosseguir com a importação** para enviar o arquivo.

   ![Importador de planilha com colunas, avisos e botões](screenshots/14.png)

### Exportar anúncios para planilha

1. No gerenciador de preços, abra **Mais ações > Exportar anúncios para planilha**.
2. Escolha o ecommerce conectado.
3. Escolha **Excel (.xlsx)** ou **CSV (.csv)**. A tela informa quantos anúncios foram encontrados.
4. Gere ou baixe o arquivo da planilha dos anúncios do canal escolhido.

   ![Exportação com canal, formato e quantidade encontrada](screenshots/15.png)

### Enviar preços para o ecommerce

1. Acesse **Cadastros > Anúncios** e entre no cartão do canal.

   ![Listagem de anúncios do canal](screenshots/37.png)

2. Pesquise por identificador, título ou nome do produto, se precisar.
3. Marque um ou mais anúncios.
4. Na barra da seleção, clique em **Enviar preços para o e-commerce**.

   ![Barra da seleção com envio de preços e de estoque](screenshots/40.png)

5. Leia o diálogo **Enviar preços dos anúncios para o e-commerce** e a pergunta **Confirma o envio dos preços dos anúncios selecionados para o e-commerce?**. Clique em **Confirmar** para enviar. Use **Cancelar** para não enviar. No gerenciador de preços, a mesma tarefa aparece como **Enviar preço para o e-commerce** no menu da linha e como **Enviar preços** em **Mais ações** da seleção.

   ![Diálogo de confirmação do envio de preços](screenshots/51.png)

### Enviar estoque para o ecommerce

1. Acesse **Cadastros > Anúncios** e entre no cartão do canal.
2. Marque um ou mais anúncios.
3. Na barra da seleção, acione **Enviar estoque**.
4. Leia o diálogo de confirmação e confirme o envio. Use **Cancelar** para não enviar.

   ![Diálogo de confirmação do envio de estoque](screenshots/43.png)

### Excluir anúncios

1. Acesse **Cadastros > Anúncios** e entre no cartão do canal.
2. Marque um ou mais anúncios.
3. Abra **Mais ações** da seleção e escolha **Excluir anúncios**.

   ![Mais ações da seleção na listagem de anúncios](screenshots/41.png)

4. Leia o diálogo de confirmação e confirme a exclusão. Use **Cancelar** para não excluir.

   ![Diálogo de confirmação da exclusão de anúncios](screenshots/42.png)

### Editar o preço de um anúncio

1. Na listagem do canal, abra **Editar preços do anúncio**.

   ![Editor de preços do anúncio](screenshots/44.png)

2. Ajuste o acréscimo do anúncio e, se houver, o da variação. Use o valor com vírgula decimal.

   ![Acréscimo no anúncio](screenshots/45.png)

   ![Acréscimo na variação](screenshots/46.png)

3. Grave o formulário para manter o preço revisado. Se abrir o resumo de envio de preços, envie ou clique em **Fechar sem enviar**. Cancele o formulário se não quiser gravar nem enviar ao ecommerce.

   ![Resumo de envio de preços do editor](screenshots/47.png)

## Informações adicionais
- **Cancelar** ou **Fechar** devolve a listagem sem aplicar a ação.
- No menu da linha do gerenciador de preços, a ação vista é **Enviar preço para o e-commerce**.
- Em **Mais ações** da listagem do canal também aparecem **Importar anúncios**, **Gerenciar preços** e **Remover anúncios finalizados**.

![Mais ações da listagem de anúncios](screenshots/38.png)
