# Integração com o Ecommerce da Olist

## Importante
- Os campos visitados nesta configuração não são obrigatórios.
- Formas de envio, formas de frete, formas de recebimento, categorias financeiras, naturezas de operação, categorias e chaves de variação usadas nos seletores precisam já estar cadastradas no ERP.
- Depósitos exibidos como não habilitado ficam de fora da seleção, porque a empresa conectada não recebe os dados da integração.
- A autenticação com o Ecommerce da Olist é automática.

## Instruções
### Instalar a integração

1. Acesse **Início > Integrações**.
2. Clique em **adicionar integração**.
3. Selecione **Ecommerce da Olist**, identificado como **Plataforma de e-commerce**.
4. Clique em **instalar**.

   ![Formulário de Conexão vazio, com Nome, Token e URL](screenshots/38.png)

5. Preencha **Nome**, **Token** e **URL**. Em **URL**, informe o endereço de acesso à loja, como www.minhalojavirtual.com.br. A tela informa: você será autenticado automaticamente com Ecommerce da Olist.

   ![Formulário de Conexão preenchido, com aviso de autenticação automática](screenshots/39.png)

6. Clique em **Conectar**. A autenticação com o Ecommerce da Olist ocorre de forma automática.

### Conferir a conexão

1. Em **Início > Integrações**, no card **Ecommerce da Olist**, clique em **gerenciar**.
2. Abra a aba **Conexão**.
3. Confira o nome preenchido e o status **conectada**.
4. Copie a URL de notificação e a URL de importação de pedidos.
5. Abra a aba **Outros**. Nessa integração instalada, a aba não exibe campos.

   ![Aba Outros sem campos adicionais](screenshots/71.png)

As outras abas são **Produtos**, **Pedidos** e **Mapeamentos**.

### Configurar produtos

1. Na integração instalada, abra a aba **Produtos**.

#### Regras de estoque

2. Em **Atualizar estoque**, escolha **Não atualizar**, **Enviar saldo físico** ou **Enviar saldo disponível**.
3. Em **Depósitos**, escolha **Todos**, **Próprios** ou um depósito já cadastrado.
4. Em **Lançamento saídas**, escolha **Usar configuração padrão da conta**, **Manual** ou o lançamento automático ao autorizar a NF, ao salvar a NF, ao salvar o pedido ou ao marcar enviado.
5. Marque ou desmarque **Estoque de segurança**.

   ![Regras de estoque, com atualização de saldo, depósitos e lançamento de saídas](screenshots/5.png)

#### Preços

6. Em **Preço**, escolha **Preço fixo**, **Conforme lista** ou **Conforme regras**. Em **Conforme lista**, use uma lista de preços já cadastrada.

   ![Preço conforme regras, com percentual e adicional de frete](screenshots/8.png)

7. Em **Conforme regras**, informe o percentual e o **Adicional de frete**.
8. Clique em **Adicionar regra de preço**.
9. Defina o adicional por valor fixo ou por faixa de peso. A forma de cálculo pode ser **Base simples** (base = preço + frete) ou **Base por dentro**. Na faixa de peso, a tela exibe um teto de frete associado ao limite da faixa.

   ![Regra de preço com percentual e adicional de frete](screenshots/10.png)

#### Fluxo do anúncio

10. Em **Enviar imagens**, escolha **Sim** ou **Apenas novos**.
11. Em **Ao importar imagens**, escolha **Importar imagens como anexos** ou **Apenas URL externa**.
12. Marque ou desmarque **atualizar Código (SKU)**, **Enviar dias preparação**, **Enviar descrição complementar**, **Criar com status ativo** e **Enviar imagem do pai como principal**.

   ![Fluxo de produtos, com imagens, SKU, descrição, status e imagem do pai](screenshots/14.png)

13. Clique em **Salvar** para gravar as regras de estoque, preço e anúncio.

### Configurar pedidos

1. Abra a aba **Pedidos**.
2. Em **Fluxo**, marque o que importar e como tratar cada item:
 - **Importar frete**
 - **Formatar nome contatos**
 - **Sincronização automática**
 - **Enviar rastreamento ao marcar enviado**
 - **Importar bônus como desconto**
 - **Importar vale-troca**
 - **Marcar entregue**
3. Em **Brindes**, escolha **Preço de venda** ou **Valor zerado**.
4. Em **Observações**, escolha **Internas** ou **Externas**.
5. Em **Divergência entre NF e pagamento**, escolha **Utilizar valor de pagamento integrado (Recomendado)** ou **Considerar Não integrado**.

   ![Fluxo de pedidos, com importação, brindes, observações e divergência de pagamento](screenshots/16.png)

6. Em **Dados Fiscais**, escolha a natureza de operação da venda em **Natureza de venda**.
7. Se quiser outra natureza para contribuintes de ICMS, marque **Natureza diferente para contribuintes de ICMS** e escolha a natureza no segundo seletor.

   ![Dados fiscais com natureza diferente para contribuintes de ICMS](screenshots/18.png)

8. Clique em **Salvar** para gravar como os pedidos importados entram no ERP e qual natureza de operação usar.

### Mapear situações de pedidos

1. Abra **Mapeamentos > Situações de Pedidos**.
2. Relacione cada situação recebida do ecommerce a uma **Situação no ERP**: **Em aberto**, **Faturado**, **Cancelado**, **Aprovado**, **Preparando envio**, **Enviado**, **Entregue**, **Pronto para envio**, **Dados incompletos**, **Não entregue** ou **Em devolução**.

   ![Mapeamento de situações de pedidos](screenshots/20.png)

3. Clique em **adicionar situações padrão** ou em **adicionar mapeamento** para incluir linhas.
4. Marque ou desmarque **retroceder situação**.
5. Clique em **Salvar** para o ERP usar a situação interna correspondente a cada situação da loja.

### Mapear formas de recebimento

1. Abra **Mapeamentos > Formas de Recebimento**.
2. Marque ou desmarque **Importar forma de recebimento nos pedidos**.
3. Em **Forma padrão**, escolha **Não definida** ou uma forma já cadastrada, como **Dinheiro**, **Cartão de crédito**, **Cartão de débito**, **Boleto**, **Depósito**, **Crediário**, **Vale-troca** ou **Pix**. A conta pode ter outras formas.
4. Em **Categoria financeira padrão**, escolha **Selecione** ou uma categoria financeira já cadastrada.
5. Adicione uma linha, escolha a forma, o **Meio** (**Banco** ou **Gateway**), a conta e informe o código da integração.

   ![Formas de recebimento com linha preenchida](screenshots/25.png)

6. Clique em **Salvar** para os pedidos importados receberem a forma de recebimento e a categoria financeira mapeadas.

### Mapear formas de frete

1. Abra **Mapeamentos > Formas de Frete**. A tabela começa sem linhas, com as colunas **Forma de envio**, **Forma de frete** e **Código na integração**. O mapeamento faz o ERP preencher a forma de frete dos pedidos importados. Acesse o link **vídeo explicativo** se quiser ver a explicação da tela.

   ![Formas de Frete sem linhas, com vídeo explicativo e Adicionar](screenshots/74.png)

2. Clique em **Adicionar**.
3. Em **Forma de envio**, abra a busca, escolha um cadastro existente e clique em **Confirmar**. **Cancelar** fecha a busca sem escolher.

   ![Busca de Forma de envio, com Confirmar e Cancelar](screenshots/75.png)

4. Escolha a **Forma de frete** daquele cadastro.
5. Informe o **Código na integração**.

   ![Linha de frete com forma de envio, forma de frete e código](screenshots/77.png)

6. Clique em **Salvar** para o ERP identificar a forma de frete dos pedidos importados.

### Mapear categorias

1. Abra **Mapeamentos > Categorias**.
2. Para cada categoria do ERP, informe o **Código da categoria no E-commerce**.

   ![Categorias do ERP e código no ecommerce](screenshots/72.png)

3. Clique em **Salvar** para associar cada categoria do ERP a um código da loja.

### Mapear variações

1. Abra **Mapeamentos > Variações**.
2. Aguarde o fim da mensagem **Carregando variações do e-commerce**.
3. Em **Chave no e-commerce**, escolha **Cor**, **Origem** ou **Tamanho** para a chave do ERP. Enquanto a chave não é escolhida, **Valor no e-commerce** só oferece **Selecione**.

   ![Variações com chave, valores e Relacionar valores pelo nome](screenshots/73.png)

4. Relacione os valores do ERP aos valores da loja.
5. Se quiser, clique em **Relacionar valores pelo nome**.
6. Clique em **Salvar** para as variações do ERP corresponderem a **Cor**, **Origem** ou **Tamanho** da loja.

## Resultado
Na integração já instalada, a aba **Conexão** mostra o nome preenchido e o status **conectada**, com as URLs de notificação e de importação de pedidos. Estoque, preços, pedidos e mapeamentos passam a valer no ERP depois de **Salvar**.

## Informações adicionais
- A aba **Outros** da integração já instalada não apresenta configurações.
- No adicional de frete por faixa, a tela mostra um teto de frete ligado ao limite da faixa.
